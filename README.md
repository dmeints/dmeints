# David A. Meints II, PE

Licensed civil engineer (Arkansas PE #18631). I design water and wastewater infrastructure that gets built, and I build the software I wish I had on those jobs.

Based in Fayetteville, Arkansas. [David@Etech.Engineer](mailto:David@Etech.Engineer)

## What I build

I have been writing tools for engineering work since before AI coding assistants existed, and I have been building with LLMs continuously since late 2022. The through-line is the same: understand how the infrastructure actually works, then turn that method into a tool other people can run.

- **[WWTP capital and life-cycle cost estimator](https://github.com/dmeints/wwtp-cost-estimator)** — Hand-coded Excel/VBA (2015–2020). Forms for pump stations and circular clarifiers take design values and write quantity takeoffs and 25-year life-cycle comparisons. This is the project that best shows engineering judgment and code in the same artifact.
- **[Agent operations system](https://github.com/dmeints/agent-ops-system)** — A 9-agent organization I designed and run as the sole human in the loop: a manager agent, specialist agents, and a Discord crew, with independent review, written acceptance criteria, and approval gates on spending, publishing, and deploys. The repo is a sanitized description plus a small, keyless Python demo of the work loop — not a dump of the production system.

I also use AI coding agents for day-to-day design-to-test work (photos of a part to parametric CAD, checked against wall thickness, fillets, and printability, then tested in real use). That workflow is described in the agent-ops write-up.

## OpenBidMap

**[OpenBidMap](https://openbidmap.com)** is a live catalog of public construction bids: daily collection across the United States, a public search site, email alerts, and record-level checks against official sources. I built and operate it, with a small AI agent crew under my direction.

It gathers publicly posted construction solicitations, normalizes the fields a bidder actually needs (agency, location, due date, category, source link), and puts them on a searchable site. Subscribers can receive alerts. New and changed records are checked against the official source, not only against the previous copy in the database.

It is a real, running service, not a mock. Charging and outreach have been turned off at times while the product is still being tightened. This page does not claim a subscriber count or revenue, and it does not include the production source. The pipeline, keys, subscriber list, and bid database stay private.

At a high level, the daily loop is: collect newly posted and updated public notices; normalize core fields and flag rows that are not construction bids; build the public site; QC samples against the official listing (identifier, source URL, and the field compared); alert subscribers only after fail-closed guards confirm today's send has not already gone out; and deploy under the same approval rules as the rest of the agent system. If a guard cannot be confirmed, the send does not go out.

**Scale, dated.** These figures are snapshots, rounded down, not a live counter.

- **Nov 18, 2026:** 5,000+ public-bid records across all 50 states and D.C.; 2,700+ live open bids that day; 30+ dated QC reviews in the first 10 days of formal QC (Nov 9–18, 2026).
- **Nov 26, 2026:** an operations check reported 2,063 open bids that morning. Daily open counts move as bids open and close, and as filters are tightened, so these two figures should not be averaged or treated as growth or decline without a defined method.

No first-pass QC rate, subscriber count, or time-saved figure is claimed here.

## Background, in brief

- Professional Engineer, Arkansas, license #18631
- M.S. and B.S., Civil Engineering, University of Arkansas
- Founder of a civil/environmental consulting practice (Enviro Tech Solutions)
- Previously: project manager and PE at McClelland Consulting Engineers; project engineer at Garver's Water Design Center
- Work has included treatment plants, lift stations, force and gravity mains, and regional water-system expansions, through design, ADEQ/ADH review, bidding, and construction-phase services

## How I work with agents

I treat agent output the way I treat a lab result or a plan set: written criteria, a second set of eyes, and a fail-closed rule on money, publishing, and facts. If a claim is unsourced, it does not ship. The agent-ops repo is the honest version of that system, including what I do *not* claim (for example, I do not publish a first-pass rate).

## Contact

- Email: [David@Etech.Engineer](mailto:David@Etech.Engineer)
- Location: Fayetteville, Arkansas

If you are a hiring manager, start with the cost estimator, the agent-ops repo, and the live OpenBidMap site above.
