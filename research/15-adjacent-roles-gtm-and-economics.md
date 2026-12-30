# Adjacent roles, GTM, and economics

Snapshot, 30 December 2026. This file extends [01-origins-and-definition.md](01-origins-and-definition.md) and [05-critiques-ethics-and-failure-modes.md](05-critiques-ethics-and-failure-modes.md). Titles vary by company. The matrix is a center of gravity, not a universal org chart.

## Why the comparison matters

FDE is both a job and a go-to-market strategy. Those two meanings are easy to confuse. Palantir’s 2019 post remains the cleanest internal definition: Devs build “one capability, many customers”; Deltas deploy platforms for “one customer, many capabilities.” Palantir rejects the consultant analogy: consultants typically produce a one-time analysis; Deltas build a long-term system the customer can keep improving. Sources: [Dev versus Delta](https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87), [FDSE day in the life](https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1).

The 2022 strategist post says Echos are theoretically more product-manager and Deltas more technical, but in practice both mix product, engineering, and strategy. [Deployment Strategist day in the life](https://blog.palantir.com/a-day-in-the-life-of-a-palantir-deployment-strategist-951cb59a5a96). Many AI startups have no Echo equivalent, so their FDEs do both jobs. [FDE Council](https://www.fdecouncil.com/insights/deployment-strategist-vs-forward-deployed-engineer/).

Shyam Sankar told Stratechery in October 2026 that “forward-deployed engineering” is “a product strategy, not a role,” and that many imitators are “jamming a sparkling form of sales engineering.” [Stratechery](https://stratechery.com/2026/an-interview-with-palantir-cto-shyam-sankar-about-the-ai-religious-war/). Barry McCardel uses the same phrase: without full commitment to the costs, imitators are “just sparkling Sales Engineering.” [FDE culture](https://www.barry.ooo/posts/fde-culture).

## Comparison matrix

| Role | Typical stage | Primary output | Writes customer production code? | How it differs from FDE |
| --- | --- | --- | --- | --- |
| Forward deployed engineer | Mostly post-sale | Working system in the customer environment; reusable patterns | Yes | Baseline |
| Solutions / sales engineer | Pre-sale | Demos, POCs, technical win | Rarely | Stops at technical yes. [Howdy](https://www.howdy.com/blog/forward-deployed-engineer-vs-solutions-sales-customer-success-engineer) |
| Solutions architect | Pre-sale and early design | Architecture, reference designs | Sometimes prototypes | Designs the plan; FDE ships and owns the running system. [FullStack](https://www.fullstack.com/blog/forward-deployed-engineer-vs-solutions-architect-who-designs-who-ships) |
| Field application engineer | Hardware lifecycle | Design-in, board bring-up, enablement | Sometimes SDK ports | Helps the customer succeed with an existing part. [The Field Engineer](https://thefieldengineer.com/blog/industry-sector/semiconductor/what-makes-a-great-field-applications-engineer/) |
| Customer success engineer | Post-launch | Onboarding, troubleshooting, adoption | Light to moderate | Enables use of the existing product |
| Technical account manager | Ongoing account life | Escalations, reviews, renewal risk | No | Advises and orchestrates. [Farasat](https://www.farasat.me/blog/technical-account-manager) |
| Implementation / PS / SI | Post-sale | Configured go-live against a playbook or SOW | Light scripts | Configures what exists. [Scaler](https://www.scaler.com/topics/forward-deployed-engineer-vs-implementation-engineer/), [Plank vs PS](https://joinplank.com/forward-deployed-engineer/vs/professional-services) |
| Management / technology consultant | Engagement-scoped | Recommendation, sometimes implementation | Rarely | Advice or billed project. [Plank vs consultant](https://joinplank.com/forward-deployed-engineer/vs/consultant) |
| Applied scientist | Research / model | Better model, evals, methods | Research/production ML, not customer embed | Improves the model. [Christian & Timbers](https://www.christianandtimbers.com/insights/fde-vs-research-engineer-vs-applied-ai-engineer) |
| Applied AI engineer | Product | Reusable AI feature or workflow | Yes, in the vendor product | Builds for many users |
| Developer advocate | One-to-many | Content, talks, docs, community | Sample apps | Broad developer adoption. [FDE Pulse](https://fdepulse.com/insights/forward-deployed-engineer-vs-developer-advocate/) |
| Product engineer | Product cycle | One capability for many customers | Yes, in the vendor product | Palantir Dev analogue. [product.engineer](https://www.product.engineer/blog/product-engineer-vs-forward-deployed-engineer) |
| Founding engineer | 0→1 | First product, stack, hiring | Yes | Stage title; founder is often the first FDE. [CRV](https://www.crv.com/content/forward-deployed-engineer) |
| SRE | Ongoing operations | Reliability of vendor services | Infra/automation | Owns vendor production; FDE owns customer deployment until handoff. [InterviewBit](https://www.interviewbit.com/varsity/blog/forward-deployed-engineer-vs-sre/) |
| Support engineer | After a system exists | Ticket resolution | Fixes inside product boundary | Reactive and ticket-scoped |
| Palantir Echo | Embedded engagement | Problem framing, stakeholders, adoption | Sometimes | Owns why/what; Delta owns how |

CRV’s hiring guide: “The non-negotiable characteristic that separates FDEs from solutions architects, sales engineers and customer success engineers is production-code ownership.” First Round’s Tiffany Siu: if a founder wants the FDE to close deals or run demos, they probably want someone closer to sales. [First Round](https://review.firstround.com/so-you-want-to-hire-a-forward-deployed-engineer/).

Baseten’s Matthew Blau: if the real pain is periodic technical guidance, a TAM may be the better hire than an FDE team. Baseten kept FDE in engineering and set a north star that 70% of FDE-built work should integrate into the product. [Baseten](https://www.baseten.co/blog/forward-deployed-engineering/).

## Historical ancestors

Embedded vendor engineering is older than Palantir.

- IBM created systems engineers in 1960 to work with marketing representatives and customer engineers. Early work was installation assistance; later it shifted to application programming and account coverage. Field-originated software such as CICS later became IBM products. [IBM Systems Journal, 1985](http://bitsavers.informatik.uni-stuttgart.de/pdf/ibm/IBM_Systems_Journal/243/ibmsj2403a4C.pdf). IEEE Annals documents IBM customer-engineering maintenance manuals from the 1930s to the 1980s. [IEEE](https://dlnext.acm.org/doi/10.1109/MAHC.2023.3345654).
- SAP MaxAttention, launched in 2003, embeds Technical Quality Managers and Engineering Architects on-site with top customers. [SAP Community](https://community.sap.com/t5/technology-blog-posts-by-sap/recap-sap-maxattention-summit-2023/ba-p/13565606).
- Oracle Advanced Customer Support provided on-site health checks, migrations, and mission-critical support. [E-3 Magazine](https://e3mag.com/en/oracle-20-tb-in-one-weekend/).

These programs share the “vendor engineer in the customer’s building” surface. They differ from Palantir-style FDE in product ambition: MaxAttention and ACS are premium support around a mature estate; Palantir’s Deltas were used to discover what the product should become.

Taiwanese coverage has also compared software FDE to MediaTek-style FAE culture. [BusinessNext](https://www.bnext.com.tw/article/91823/forward-deployed-engineer-fae).

## GTM and org placement

ICONIQ’s 2026 report says 37% of surveyed AI builders already employ FDEs, 22% are hiring them, and 50% plan to make the role a permanent part of GTM. Pricing is fragmented: 30% bundle FDEs into the subscription, 29% charge a separate professional-services fee, and 25% run a hybrid. [ICONIQ](https://www.iconiq.com/growth/reports/the-fde-advantage-turning-deployment-into-compounding-value).

Org placement is unsettled. Ramp houses FDEs in engineering because the work feeds the roadmap. Anthropic places the function in GTM. OpenAI says FDEs complement GTM where the path to production is uncertain. First Round’s James Honsa: FDE is “definitionally an upmarket motion” and should not be used if the end state is PLG freemium.

Bloomberg’s 2011 Palantir profile already described FDEs as a substitute for traditional salespeople. [Bloomberg archive](https://web.archive.org/web/20200922010507/https:/www.bloomberg.com/news/articles/2011-11-22/palantir-the-war-on-terrors-secret-weapon). Bloomberg’s 2024 boot-camp story shows Palantir later adding a high-touch commercial motion. [Bloomberg, 2024](https://www.bloomberg.com/news/articles/2024-04-23/inside-palantir-s-ai-sales-secret-weapon-software-boot-camp).

Sankar’s Stratechery argument: if customer problems sit on a Gaussian distribution, average the signal and build one product. If they sit on a power law, solve the hardest customer first and generalize from specific to general. He says FDEs belong in the product organization, not GTM.

## Economics

Two poles dominate the 2025–2026 debate.

One pole: trade early gross margin for a moat. Joe Schmidt cites ServiceNow’s 63.2% and Workday’s 54.1% gross margins at IPO, later rising toward software norms. [a16z](https://a16z.com/services-led-growth/). Sequoia’s “Services: The New Software” argues the next giant company may sell the work rather than the tool. [Sequoia](https://sequoiacap.com/article/services-the-new-software).

The other pole: if field work does not compound, the company is a consultancy with a software multiple. Marc Andrusko: Palantir is a category of one; most copycats risk becoming “Accenture for X” with a nicer front-end. [a16z Palantirization](https://a16z.com/the-palantirization-of-everything/). Rocio Wu, F-Prime: “If every deal requires bespoke engineering, you don’t have a product; you have a consultancy with a logo.” She also writes that if more than 30–40% of deployments need heavy FDE effort, the problem is product design. [F-Prime](https://www.fprimecapital.com/blog/the-uncomfortable-truth-about-fdes/).

Palantir’s 2020 S-1 describes software engineers rotating between field and development, and uses contribution margin because deployment and expansion costs sit in both cost of revenue and sales and marketing. [S-1](https://www.sec.gov/Archives/edgar/data/1321655/000119312520230013/d904406ds1.htm). Qureshi wrote that by 2024 Palantir had completed a rare services-to-product pivot, with about 80% gross margins versus Accenture’s 32%. ObjectStack’s FY2025 comparison — Palantir about $1.01 million revenue per employee and ~82% gross margin versus Accenture about $89,000 and 31.9% — argues the gap is the substrate the FDE writes into. [ObjectStack](https://www.objectos.ai/en/blog/forward-deployed-engineer-trap/). RecaTools, reading Palantir’s Q1 2026 filing, computed 86.8% GAAP gross margin and warned that this does not mean FDEs run at 87% margin. [RecaTools](https://recatools.com/guides/fde-provider-view-2026/).

Forrester’s Ashutosh Sharma counted roughly $9 billion committed between 4 May and 15 July 2026 by Anthropic, OpenAI, AWS, and Microsoft. Tomasz Tunguz totaled about $9.75–10 billion across five companies. Sources: [Forrester](https://www.forrester.com/blogs/forward-deployed-engineers-are-the-training-wheels-for-ai-reinvention/), [Tunguz](https://tomtunguz.com/fde-arms-race/).

## Additional critiques from this pass

- Fast Company, Enrique Dans: “If intelligence were a true utility, you wouldn’t need to send people to every customer to make the faucet work.” [Fast Company](https://www.fastcompany.com/91544792/why-big-ai-companies-embedding-engineers-customers-what-does-that-mean).
- Forrester: FDEs are “training wheels” that work only if someone eventually takes them off; the long-run answer is internal FDE capability. Forrester’s June 2026 report says provider-embedded FDEs can accelerate outcomes and, used poorly, create bespoke one-offs, unclear ownership, and lock-in. [Forrester report](https://www.forrester.com/report/forward-deployed-engineers-use-provider-embedded-builders-to-improve-outcomes/RES197133).
- Insight Partners: the fastest way to lose an FDE is to make them “the permanent glue between the customer and the product.” [Insight Partners](https://www.insightpartners.com/ideas/scaling-fde-bench/).
- CRV names three failure modes: services drift, burnout, and field learning that never reaches product.
- Sequoia’s Edra memo: getting a general-purpose model up to speed on tribal knowledge via FDEs, documentation, or consultants is “slow, expensive and has to be redone every time a process changes.” [Sequoia Edra](https://sequoiacap.com/article/partnering-with-edra-context-for-agents-at-scale).

## Academic work

- Kim & Hwang, SSRN, March 2026: taxonomy of product ownership, bidirectional knowledge flow, and productization loop. [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6374660).
- Siddiqui, SSRN, September 2026: six-dimension taxonomy separating FDE from SWE, ML research, SA, and sales/systems engineer. [SSRN](https://doi.org/10.2139/ssrn.7472198).
- IEEE RE 2026: FDE as a requirements boundary role; missing durable requirements layer as a scaling bottleneck. [IEEE](https://doi.org/10.1109/re68928.2026.00035).
- arXiv, November 2026: whether LLM agents can act as FDEs for enterprise text-to-SQL requirement discovery. [arXiv](https://arxiv.org/html/2611.03551).

## Additional demand figures

- Lightcast, September 2026: U.S. FDE postings rose from about 200 in 2024 to about 1,200 in 2025, with more than 5,200 in the first seven months of 2026. [Lightcast](https://lightcast.io/resources/blog/forward-deployed-engineer-ai-job).
- First Round and a16z both cite roughly 800% growth in FDE listings from January to September 2025.
- TechCrunch, reporting Christian & Timbers: hiring intent jumped from 5–10% of surveyed companies at the start of 2026 to 70% by the end of Q2.

## Curriculum implication

Teach students to classify a posting by stage, output, code ownership, and product-feedback loop. Teach founders and buyers the same test: if custom effort per customer is not declining, the model is masking a product problem. Time-box embedding, retain IP, and measure whether the next deployment needs fewer engineer-months than the last.
