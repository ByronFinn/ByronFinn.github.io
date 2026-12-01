# SaaS After Code Commoditization: Moats, Margins, and Limits

- Date: 2026-12-01
- Author: ByF
- URL: https://blog.baifan.site/en/saas-moats-after-code-commoditization/
- Description: Code is turning into disposable output, eroding SaaS wrappers, per-seat billing, and vertical focus—while production integrity still costs real engineering.

---


For twenty years, the easiest cash machine in tech was taking an unglamorous niche, wrapping a SQL database in a tidy interface, billing monthly per head, and letting migration headaches lock customers in. In *Software Ate the World. Now It’s Starving to Death.*, investor Andrew Wilkinson calls these businesses "the dry cleaners and car washes of the internet"—boring, high-margin, and compounding while nobody looks.

Code is turning into cheap disposable stock, and that tollbooth doesn't hold anymore.

<!-- more -->

## A Business Built on Moving Pain

After Marc Andreessen declared in 2011 that software was eating the world, subscriptions turned into private equity's favorite asset class. High gross margins, sticky renewals, and predictable cash flow funded tens of billions in buyout wealth for firms like Vista, Thoma Bravo, and Constellation Software.

Brad Gerstner recently boiled the current investment filter down to one line: **"You want to own businesses that get better as the models get smarter."**

Hold that yardstick up against the software market, and roughly 95% of mid-market SaaS looks sick overnight.

At founder dinners, the favorite sedative is still the vinyl analogy: people swore streaming would kill record stores, yet vinyl shops are still around. Fair enough—except the guy who owned a chain of record stores in 1995 flew private, and the guy running a boutique vinyl shop today drives a beat-up sedan. Software isn't vanishing. Ten years from now there will be orders of magnitude more of it running everywhere. What's dying is the 80% gross margin, the switching-cost moat, and the old deal where writing CRUD once let you collect rent forever.

Legacy accounts won't drop to zero tomorrow. Zombie subscriptions nobody remembers to cancel, Fortune 500 bloatware, heavy compliance niches, and forty-year-old mainframes nobody dares breathe on will limp along for years. Pricing power and new demand, though, are bleeding out every quarter.

## The Prompt Box Swallowed the Doorway

Everyone in internet businesses watched how old-school Google starved TripAdvisor. In 2010, searching "hotels in New York" sent you to TripAdvisor. By 2020, Google dropped its own booking widget right at the top of the search results and kept the toll.

OpenAI, Anthropic, and Google are running the exact same play now, except the choke point moved from the search bar to the prompt box. Over the past two years, routine model updates flattened whole venture-backed categories into native features: Stack Overflow's monthly questions cratered as developers stopped leaving the terminal; Chegg lost almost its entire market cap; VC darlings like Tome and Jasper watched standalone slide and copy apps wither once artifacts and project context shipped inline; Anthropic dropped Claude Cowork alongside open-source plugins, and Wall Street wiped roughly $285 billion off SaaS market caps in two days.

Worse still for incumbents, the act of "switching software" is disappearing. Even if someone puts a free open-source Photoshop clone on GitHub, most companies will happily keep paying Adobe just to avoid hunting down binaries, hosting files, migrating legacy assets, and retraining muscle memory. When you drop a messy CSV into a chat window or describe a video edit, the model doesn't send you to a SaaS signup page or a GitHub repo. It builds the interface and underlying logic inline, right inside the window. You never switched to a competitor; you never left the prompt box.

## Fewer Seats, Less Need for Screens

Even if customers leave their contracts intact tomorrow, SaaS runs face-first into ugly arithmetic: per-seat pricing breaks when headcount shrinks.

B2B software printed money for two decades by charging $100 a month per human eyeball. When one manager supervising five agents does the work of thirty support or junior sales reps, the company might keep its Zendesk or Salesforce account—while canceling twenty-nine seats before lunch.

Step back and ask why a company ever needed forty separate SaaS subscriptions in the first place. Human brains can't read raw database tables. Most enterprise software is just menus, buttons, and confirmation modals layered over SQL so carbon-based clerks can click safely. Agents don't care about pretty Kanban boards or onboarding tooltips. Hand an agent credentials, and it hits raw endpoints or queries state directly. Once humans step out of the loop, 90% of application UI has no reason to exist.

Silicon Valley's newest coping slogan is "make your product agent-friendly with clean APIs and agent SEO!" Follow that thought for five minutes. Where does an unemotional, ruthlessly rational agent send its budget? Straight to the cheapest commodity endpoint. Give the model a bit more permission, and it skips paying for a two-hundred-line wrapper API by writing the code itself on the spot.

Small software companies used to survive Big Tech because big companies guarded their opportunity cost. Even Google couldn't justify yanking fifty expensive engineers, PMs, and designers off Search Ads to build niche software for dry cleaners, vet clinics, or mid-market trade brokers. Focus worked as a shield while senior human talent stayed zero-sum: saying yes to flights and hotels meant saying no to ten thousand tiny verticals. Turn coding and UI layout into background compute, and that trade-off vanishes. Once marginal engineering cost tracks the electric bill, platforms absorb long-tail niches on demand.

## Disposable Software Works, Until the Production Bill Comes Due

Once writing code costs roughly what the electricity costs, software changes character. Building an internal tool used to take several engineers for a few months, so companies treated software as a fixed asset—buy a license, deploy it, pay annual upkeep. When spinning up a custom screen to clean a messy CSV takes two minutes in a chat window, you use it like a paper cup and close the tab when you're done. Nobody buys a monthly subscription for a paper cup. Even "taste," the last high ground designers cling to, gets eroded—great client design work mostly comes down to asking twenty sharp questions, picking the client's pocket watch to tell them the time, and translating the answer cleanly onto a screen. Patiently interrogating vague wishes and rendering a clean layout happens to be what conversational models already do remarkably well.

That much holds up. Once the essay shifts to "cloning Adobe in ten days" and "generating Excel in eight seconds," though, anyone who has spent time maintaining production code starts reaching for cold water.

In October 2026, Brandon Thomas genuinely used Claude Opus 5.5 to open-source seven Rust clones under ArtCraft, including PhotoCraft, which parses layered `.psd` files and exposes MCP hooks for agents. Impressive work—until you read his own repository documentation. Real Photoshop parity still sits well below 50%, testers put daily usability around 25–35%, and basic brush lag and shortcut glitches show up immediately. In real software, the first 60% of menus and scaffolding takes ten days; the last 20%—CMYK color consistency, cursed legacy `.psd` files from 2004, memory stability on giant canvases—eats hundreds of engineer-years.

Even looser is taking a recent 50-hour benchmark prototype of Excel and fitting a neat 7x annual curve down to "8 seconds to generate Microsoft Excel in 2031." Rendering a grid that runs `SUM()` in eight seconds is a party trick. Guaranteeing deterministic floating-point math, multi-tenant row permissions, audit trails, and zero silent corruption when three accountants edit the same workbook at once doesn't shrink along a clean PowerPoint curve.

As we dug into in [The Next Phase of AI Coding: Rebuilding the SDLC]({{< ref "posts/2026-10-11-agent-native-sdlc" >}}), knocking typing cost down to zero only moves the bottleneck into verification and explicit constraints. And in [Rethinking Team Division of Labor]({{< ref "posts/2026-08-03-team-roles-evolution-ai-era" >}}), when writing code gets cheap, scarcity retreats to judgment—and to whoever has to take the blame at 2 a.m. when production catches fire. Spinning up screens in eight seconds is easy; standing behind data integrity in production never becomes free.

## What Still Commands a Price When Code Is Free

Strip away the neat exponential curves, and the direction of software economics is settled: the business is turning into e-commerce.

There will be vastly more software ten years from now—cheap as plastic produce bags, generated on the spot and thrown out when the task ends. Pure code vendors simply won't fund private equity empires on 80% gross margins anymore; they'll grind out thin margins in an endless commodity aisle.

Once code itself is abundant, durable profit clings to assets outside the repo: cheap compute and default chat distribution at the top, or messy real-world moats at the bottom—physical warehouses, hardware, entrenched multi-sided networks, and regulated licenses where a real legal entity has to put its neck on the block when things break.

Twenty years of collecting fat tolls on database wrappers and migration friction is over. The craft of writing code still exists; people just won't keep paying monthly rent for tools they can spin up and throw away before lunch.

