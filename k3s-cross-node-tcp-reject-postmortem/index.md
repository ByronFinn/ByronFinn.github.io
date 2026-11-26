# 一次 k3s 跨节点连接被拒的三层排查：netfilter 内核态、Scan 静默失败与内存里的驱动

- Date: 2026-11-26
- Author: ByF
- URL: https://blog.baifan.site/k3s-cross-node-tcp-reject-postmortem/
- Description: 三节点 k3s 集群里，被 netpol 管控的 Pod 拒绝一切跨节点新建 TCP，从规则、内核版本一路查到整机 reboot 才收敛。随后又挖出长任务 Job 因 pgx Scan 吞掉 NULL 被误判中断，以及 runfile 驱动模块只活在内存里的 reboot 炸弹。

---


环境先交代清楚：三节点 k3s v1.36.5+k3s1（三台全是 control-plane + etcd），CNI 是 k3s 内置的 flannel vxlan + kube-router netpol（用 iptables 1.8.7 nf_tables 后端 + ipset 7.15 做 per-pod 匹配），Ubuntu，内核三个节点各不相同（这后来成了一个诱饵）。业务侧是一个 Go 1.26 的平台服务，走 pgx v5 连 PostgreSQL，长任务类算子以 batch/v1 Job 跑在集群里。

<!-- more -->

## 一、现象：REJECT 而不是 timeout

故障的表象很朴素：跑在 `app` namespace 的一次性 Job 连接跨节点上的 MinIO/PG 时，立刻拿到 `connection refused`。

这里有个值钱的细节：**refused 而不是 timeout**。timeout 是黑洞（包被 DROP，发送方等 SYN-ACK 等到死）；refused 是有人明确回了 RST/ICMP port-unreachable。kube-router 的 netpol deny 实现恰好用的是 REJECT。所以「秒拒」这个形态从第一天就指向**规则评估路径**，与路由黑洞无关——虽然我们后来还是花了不少时间在路由层打转。

完整矩阵测下来更有意思：

| 源 → 目的 | 结果 |
|---|---|
| 同节点 Pod → 被管控 Pod | 正常 |
| 既有连接（conntrack ESTABLISHED） | 正常 |
| work 节点 Pod → 同状态 Pod | 正常 |
| 任意节点 Pod → gpu 节点上的被管控 Pod（新建 TCP） | **全拒** |

新建的、跨节点的、落到特定节点的，才拒。既有连接活着说明规则被评估过且放行过；work 节点同状态完全正常，排除了 netpol 清单本身写错。

## 二、走弯路的部分（这部分不该略过）

复盘的价值一半在结论，一半在哪些假设被证伪、为什么会被误导。

**假设一：netpol 逐 pod 放行集合的同步竞态。** kube-router 对 namespaceSelector 类 policy 的跨节点 set 同步存在分钟级窗口。这个假设的诱因是我们确实观测到过约 150 秒的收敛延迟。证伪手段很直接：把重试上限拉到 450 秒，依然全拒。竞态窗口假设出局。

**假设二：ipset 数据错误。** 实测 `ipset list`：SRC/DST 集成员完整、新 Pod IP 秒级入集、手工 annotate 触发 resync 后旧 IP 清理正常。数据没毛病。

**假设三：内核版本回归。** 三个节点内核分别是 5.15.0-190（坏）、186（好）、185。190 与 186 只差四个 patch——这个相关性弱到本不该认真，但当时所有别的路都堵死了，我们还是做了降级。降级本身后来被证明是有效的——但**真正起作用的是降级操作附带的整机 reboot，内核版本本身无关**。这是本次复盘里最讽刺的一条：正确的结果，错误的理由。如果不是后续证据把「版本」这个解释拆穿，我们大概会拿着错误的归因心满意足地收工。

**假设四：观测层告诉我们的一切。** 这是最贵的一课。当时拿到了两条互相矛盾的观测：

- `nft monitor trace` 显示 SYN 明确到达了 gpu 节点的 FORWARD 钩子，且被匹配到别的 Pod 的 jump 规则后丢弃——包的 dst 在 FORWARD 评估时「错位」了；
- 顶部手工插入的、无任何 set 条件的精确 dst 匹配 LOG 规则，counter 恒为 0——按 trace 的说法，它本该命中。

iptables-nft 用户态视图与内核实际行为脱节。当**观测工具自己不可信**时，继续在规则层做二分是浪费弹药。这和 [`df -h` 看不出磁盘满]({{< relref "posts/2026-10-26-inode-exhaustion-docker-login-failure.md" >}}) 是同一种处境：你拿不到一句「我错了」，只会拿到一个自洽但错误的答案。正确的问题于是变成：「这个节点的内核 netfilter 数据结构是不是已经损坏」。而验证它的唯一干净手段是清零内核态——reboot。

`systemctl restart k3s` 之所以无效，是因为它只重启控制面（kube-router controller 会确定性重建全部 iptables/ipset），**内核里已经损坏的状态（conntrack、nft ruleset 的内核实例）原样保留**，重建后的规则撞上同一个坏掉的底座，行为完全复现。reboot 清空一切，故障消失。

顺手沉淀一个判断准则：**「控制面重启无效 + 用户态观测自相矛盾」的组合，指向内核态损坏，先 reboot 再继续查**。reboot 是排除法里最便宜的一刀。

## 三、第二层：Job 跑完了，平台却判它「中断」

网络恢复之后，端到端链路仍然不过：长任务 Job 的 Pod 状态 Completed、回执和产物都写进了 MinIO，但平台侧的 jobs 行永远停在 `running`，15 分钟后被启动对账兜底逻辑判成 `E_INTERRUPTED`（「执行中断，可恢复」）。

短任务类 Job 一切正常。只有长任务类 Job 会这样。

用 SIGQUIT 加 `GOTRACEBACK=all` 抓全量 goroutine 栈，确认 watcher goroutine 活得好好的，停在 ticker 的 select 上等下个周期——它每 5 秒确实在扫表。那就只剩一种可能：**它扫到了行，但把行弄丢了**。加一行 `running_rows` 日志进诊断镜像，答案立刻出来：恒为 0，而 psql 里明明躺着一行 `state='running'`。

SQL 没有错，条件逐字比对过。问题在 Scan：

```go
var record, reservation string
rows.Scan(&t.id, &t.name, &t.startedAt, &record, &reservation, ...)
// Scan 失败 → continue，静默吞行
```

长任务类 Job 不走计费预留，`reservation_id` 是 NULL。SQL 里写的是 `reservation_id::text`——**`::text` 强转不消除 NULL**，pgx 把 NULL 扫进 `string` 字段时整行直接报错，能接住 NULL 的只有 `*string`（Scan 时传 `&field`，即 `**string`）或可空类型。报错被 `continue` 吃掉，一行不匹配，行行不匹配，`running_rows` 恒 0。修法是把可空列字段改成 `*string`，并且让 Scan 失败显式告警而不是静默跳过。

这一层的教训是通用性的：**`continue` 吞掉 Scan 错误的那一刻，观察者和被观察者就分家了**。watcher 自己以为「没有要处理的行」，数据库里明明躺着一行——两边都忠于各自的观测，而连接两边的那个细节（NULL 到非指针的转换失败）恰好没有日志。凡是「A 说有、B 说没有」的分歧，先找 A 和 B 之间那个**没有日志的转换层**。这和 [git add 返回 0 却拒绝暂存]({{< relref "posts/2026-10-09-git-add-silent-failure-stat-cache-plumbing.md" >}}) 是同一种病：命令自认为成功，状态却没落地，区别只是这次被吞掉的是一整行数据。

## 四、第三层：只在内存里活着的驱动

清完前两层，扫尾时发现 `kube-system` 里躺着一个 31 天大的 nvidia-device-plugin Pod（gpu 节点），CrashLoopBackOff，34 次重启——而重启的起点精确地落在 gpu 节点那次 reboot 之后的几分钟里。

`lastState.terminated.message` 给出了完整答案：

```
OCI runtime create failed: ... failed to generate CDI spec for mode "auto":
failed to initialize NVML: Driver Not Loaded
```

上节点验证：`lsmod | grep nvidia` 为 0，`nvidia-smi` 报无法与驱动通信，PCIe 设备还在（01:00.0），用户态驱动还在（`/usr/bin/nvidia-smi`、libnvidia-ml，580.126.09），`/usr/src/nvidia-580.126.09` 有源码树，`/var/log/nvidia-installer.log` 停在 8 月 21 日。

然后是最有意思的部分：**四个内核目录（186/190/191/194）里都找不到 nvidia 内核模块文件**。dpkg 里只有 container-toolkit，没有驱动包；dkms 命令不存在。

拼起来是这样的：驱动是 8 月 21 日用 runfile 装的，模块编译进了**当时运行的那个内核**的 `/lib/modules/<kver>/` 目录。此后机器上装过 191、194 两个新内核但从未重启进过它们，模块文件后来又被清理掉了（apt 清理或手动，细节已不可考）——但**已经加载进内存的模块不受磁盘文件删除影响**。于是过去三十天里，`nvidia-smi` 正常、device-plugin 正常、GPU 资源正常，一切安静。

直到我们 reboot。

内核换到 186，内存里的模块清空，磁盘上没有任何内核有它的模块。NVML 找不到驱动，CDI modifier 无法生成 spec，容器创建失败，CrashLoopBackOff。`dkms` 缺席意味着没有任何机制会在换内核后自动重编译——这台机器的 GPU 驱动从安装那天起就是一个**只在单次内核生命周期内有效的临时状态**，是 reboot 把它引爆的。

修复路径（已执行）：先试了 `nvidia-installer -k <kver>`——580 系的新版 installer 已改为包管理器模式，在没有配置 NVIDIA apt 仓库的机器上直接报 "No package found"，此路不通。最终走发行版仓库：`apt install nvidia-driver-580`（jammy-updates/restricted，580.178.04，经 USTC 镜像），DKMS 自动对 186 内核完成编译注册（`dkms status` 显示 `nvidia/580.178.04, 5.15.0-186-generic: installed`），`modprobe nvidia` 后 `nvidia-smi` 恢复（RTX 4060 Ti，Driver 580.178.04 / CUDA 13.0），device-plugin 的 Pod 重建后 1/1 Running，节点重新注册 `nvidia.com/gpu: 4`（time-slicing ×4）。同主版本升级（580.126.09 → 580.178.04）在 NVIDIA 的 minor version compatibility 下无需动容器工具链。这个方案顺带把历史遗留也清掉了：DKMS 接管后，内核变更时模块自动重建，「下次 reboot 会坏」的炸弹被拆除。

## 五、三条准则

三件事，三种失败模式，各留一条准则：

1. **内核态损坏的诊断**：用户态观测工具（iptables-nft/nft/ipset）自身不可信时，别再在规则层二分。控制面重启无效 + 观测自相矛盾 → reboot 清零内核态，用排除法验证。「正确的结果配错误的理由」是下一个事故的起点——降级有效的原因是 reboot 而不是版本，这个归因必须拆穿。
2. **静默吞行**：Scan 错误进 `continue` 而不进日志，等于把观察者与被观察者拆开。可空列用指针接；NULL 经过 `::text` 依然是 NULL，这是 pgx 使用者最容易踩的盲点。
3. **内存里的模块**：`lsmod` 有而磁盘无，是一个只在当次开机内成立的临时状态。对 GPU 节点，reboot 前先确认模块有 DKMS 或等价的重建机制，否则一次无害的内核变更就是一次 GPU 故障。

排查顺序上最后值得复述的一个细节：`connection refused` 与 `timeout` 的分野，从一开始就把问题空间砍掉了一半。refused 意味着有人回答——有人回答意味着路径通、规则在评估——剩下的问题只是「谁在评估、为什么评错」。养成先区分这两种失败形态的习惯，比任何高级观测工具都便宜。

