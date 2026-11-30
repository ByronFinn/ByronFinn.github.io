# Reducing Architectural Entropy: A Governance Prompt You Can Hand to an Agent

- Date: 2026-11-30
- Author: ByF
- URL: https://blog.baifan.site/en/codebase-entropy-governance-prompt/
- Description: A long-horizon prompt for coding agents: one authoritative source per concept, one canonical implementation per responsibility, deep modules, and a deletion test — migrating callers, deleting replaced code, and converting conventions into machine-enforced regression guards.

---


Hand a repository to an agent for "an architecture pass" and the first round usually comes back like this: a new `internal/core` abstraction layer, plus an eight-hundred-line migration plan. The old callers are still in place, nothing calls the new layer, or half the codebase does. Two weeks later, in review, you notice two things — it will add abstractions all day long, and it has no motive whatsoever to delete anything.

<!-- more -->

## Agents feel no pain, so "done" has to be redefined

Human refactoring is driven by pain. You fix the same bug three times, write the same state synchronization three times, and only then do you agree to tear it apart. An agent has none of that. Its reward signal is "the task looks finished," and the cheapest way to make work look finished is to add another layer.

So the first job of a prompt like this is to convert "done" from a feeling into a verifiable state: callers migrated, replaced code deleted, behavioral baseline untouched, regression guard wired into CI. Miss any one of those and the whole exercise amounts to one more thing the repository now has to maintain.

The second job is to supply a direction. Without a reference point, "simplify" degenerates into shuffling directories — `pkg/utils` split into `pkg/helpers` and `pkg/common`, same line count, twice the cognitive load.

## Seven invariants only hold if they interlock

Single source of truth, canonical implementation, deep modules, high cohesion and low coupling, locality of change, deletion over accumulation, enforceable architecture. Each one sounds like a slogan in isolation. Their actual value is that they block each other's escape routes.

- Without "deletion over accumulation," the first five can be faked by adding a unified layer: the authoritative source becomes a README in a new directory while the old implementation keeps running.
- Without "enforceable architecture," the other six survive about three months. A convention that lives only in a document is a convention the next person — or the next agent — can route around, and this time it has a new directory to hide behind.
- "Deep modules" only means something once you apply the deletion test: if removing the layer just pushes the complexity back onto the callers, the layer encapsulated nothing; if the complexity evaporates, the layer was never needed.

Item 6 is the mechanism, item 7 is the preservative, the other five are the criteria. In the text they read as a flat list. In engineering terms they form a single causal chain.

## The four sections that carry the weight

What decides the outcome is not the seven properties; it is the parts that look like process description further down.

**The ideal-state premise.** "Assume today is day one, but we already know every real requirement" gives the agent a direction to converge on, and quietly rules out speculative abstractions kept alive for hypothetical compatibility. Without it, the agent performs local-optimum shuffling around whatever exists today.

**A complete round, every round.** Scan, find entropy, analyze callers, choose the lowest-complexity option, build a behavioral baseline, migrate, delete the replaced code, review independently, verify, add a guard, record. The only hard constraint in that chain is the last clause: never introduce a new abstraction, directory, or interface without migrating existing callers. Half-finished structures piling up is the standard failure mode of long-horizon agent work, and this clause is the only brake.

**The deletion test.** Ousterhout's criterion for deep modules, compressed into one executable question: if this layer disappears, does the complexity vanish or spread? It kills most "uniformity for uniformity's sake" middle layers before they get written.

**Isolation and batching.** A separate worktree, one commit per batch of effective change, a maintained progress file and a pending-decisions pool. Product questions get recorded and skipped rather than blocking everything else — a long autonomous run that stalls on the first item requiring human judgment spends the rest of its budget spinning.

There is also a negative list that reads like boilerplate and isn't: no over-abstraction, no pointless directory moves, no sacrificing readability for line count, no merging semantically distinct concepts for formal symmetry. Agents are strongly inclined to mistake tidier for more correct. Those four lines exist for that inclination.

## The prompt, in full

Below is the English rendering. The Chinese original is the authoritative text; this version trades literal fidelity for the same operational meaning, which is what a prompt actually needs.

```text {linenos=false}
Run a systematic program of architectural entropy reduction, normalization, module decoupling, and complexity governance across the entire project, evolving it step by step into a cloud-native engineering system that is highly regular, easy to understand, easy to maintain, and suitable for large numbers of agents developing in parallel.

Core premise:

Assume today is the first day this product exists, but we already know
every real requirement, business constraint, and product shape it will have.
Think about what this codebase should look like in the ideal case,
then converge toward that state through refactoring that is safe, incremental, and verifiable.

Pursue the following engineering properties:

1. Single Source of Truth
   Every business rule, data definition, configuration, state, and design convention
   should have exactly one unambiguous authoritative source.

2. Canonical Implementation
   Keep exactly one standard implementation per semantic concept and per responsibility.
   Eliminate legacy parallel implementations, duplicated logic, temporary patches,
   meaningless compatibility layers, and multiple coexisting technology stacks.
   Preserve compatibility only where a real caller or an explicit contract requires it.

3. Deep Modules
   Per John Ousterhout's A Philosophy of Software Design:
   hide complexity inside, expose capability through interfaces as simple and stable as possible.
   Reduce shallow modules, meaningless forwarding layers, and abstractions that leak internal details.

4. High Cohesion, Low Coupling
   Every module has an explicit responsibility, owner, and dependency direction.
   Modules are internally cohesive and interact through stable contracts.
   Eliminate circular dependencies, implicit coupling, cross-layer access, and shared mutable state.

5. Locality of Change
   Changing a single business concept should require editing one logical location wherever possible.
   Eliminate situations where one requirement forces synchronized edits across a pile of unrelated files.

6. Deletion over Accumulation
   Ask first whether complexity can be deleted.
   Every time a new canonical implementation lands, migrate the existing callers,
   delete the implementation it replaces once safety is confirmed.
   Never let old and new systems coexist for long.

7. Enforceable Architecture
   Turn established engineering conventions into machine-enforceable constraints:
   type systems, linters, AST checks, contract tests, and CI,
   so future work cannot reintroduce chaos that was already eliminated.

Execution flow:

Start by understanding the codebase as it actually is: the real business logic,
architecture, historical decisions, module relationships, tech stack, existing tests,
and production constraints.

Build a complete architecture map, dependency graph, state-ownership map,
inventory of duplicate implementations, inventory of technology choices,
and inventory of convention deviations.

Inspect and govern each area in turn:

- UI components and the design system
- Business logic and domain models
- API surface and data contracts
- State management and data flow
- Data access and caching
- Configuration and environment variables
- Error handling and retry policy
- Logging and observability
- Authorization and authentication
- Naming, directory structure, and module boundaries
- Utility functions and shared infrastructure
- Tests, build, and developer tooling

Run this loop continuously:

Scan the whole system
→ find architectural entropy and convention drift
→ analyze real callers and dependency relationships
→ propose several refactoring options
→ pick the one with the lowest total complexity
→ establish a behavioral baseline and tests
→ complete one batch of full migrations
→ delete the implementations that were replaced
→ review independently
→ verify
→ add regression guards
→ record the result and start the next round

Every round must be a complete unit of work. Never introduce a new abstraction,
new directory, or new interface without migrating the existing callers.

Apply the Deletion Test to every layer of abstraction:
if this layer disappeared, would the complexity vanish, or would it spread to the callers?
Only abstractions that genuinely encapsulate complexity are worth keeping.

Acceptance criteria:

- Every core business concept has one authoritative implementation.
- Every core module has a clear responsibility and a public interface.
- No semantic concept has multiple undocumented implementations.
- No core module has an unapproved circular dependency.
- Business logic is properly decoupled from UI, storage, framework, and external services.
- New features can be delivered within well-defined module boundaries.
- Established architectural conventions have automated regression checks.
- All existing behavior, data compatibility, and external contracts are preserved.

Do not over-abstract, do not move directories for no reason, do not sacrifice
readability to reduce line count, and do not merge semantically distinct concepts
for the sake of formal uniformity.

Work inside an isolated Git worktree. Commit only after tests pass, one commit
per batch of effective improvement. Continuously maintain a progress file,
architecture decision records, and a pool of optimization tasks.

When something requires a product decision, a major architectural change, or a
breaking migration, record it as pending confirmation and continue with other
independent tasks.

Do not ask whether to continue after each round. Keep executing until all
high-value governance tasks have converged; where a decision is required, make
the best call from my prior decisions, first principles, and best practices.
```

## How to run it, and where it breaks

**Use it as a task instruction, not a standing rule.** The text runs to a few thousand tokens; loading it into every conversation is pure waste. It belongs in a one-off, long-horizon task. What stays in the repository should be its output — ADRs, directory constraints, lint rules, contract tests. For how to layer standing context, see {{< ref "/posts/2026-10-11-agent-native-sdlc.md" >}} on rebuilding the SDLC around agents.

**First round produces a map, not commits.** Let it deliver the architecture map, dependency graph, duplicate-implementation inventory, and convention-deviation list first, review those yourself, and only then let it touch code. Reverse the order and you inherit a batch of entangled moves that cannot be reverted individually. {{< ref "/posts/2026-06-29-claude-code-plan-mode.md" >}} covers the same trade-off from a different angle: the quality of the planning artifact determines whether execution converges.

**The pending-decisions pool is not an escape hatch.** The design exists to stop the agent from adjudicating ambiguous semantics on its own and baking a wrong definition into a core module. That only works if it actually records the questions instead of using "needs a decision" as an excuse to skip hard parts — which is why the progress file has to reconcile against the task pool.

**Say plainly where it fails.** Greenfield projects do not need it, and neither does a script repository you will throw away in two weeks. A repository with no tests is the worst fit: without a behavioral baseline, "safe, incremental, verifiable" has nothing to stand on. The agent can only infer behavior by reading code, and it pays for its mistakes in production.

Every acceptance criterion in this prompt can be judged true or false, which is why it outlasts most "architecture optimization" prompts. What it cannot police is migration correctness: the deletion test proves a layer is redundant, it does not prove that layer had no customer-specific branch buried inside. Semantic equivalence still comes down to a human reading the diff.

