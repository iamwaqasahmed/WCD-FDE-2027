# Adjacent roles, GTM, and economics

## Two meanings

FDE is both a job and a go-to-market strategy. Palantir’s 2019 post defines the job. Sankar’s 2026 interview defines the strategy: solve the hardest customer, then generalize. Confusing the two produces cargo-cult hiring.

## Comparison

| Role | Typical stage | Writes customer production code? | Difference from FDE |
| --- | --- | --- | --- |
| FDE | Mostly post-sale, sometimes full lifecycle | Yes | Baseline |
| Solutions / sales engineer | Pre-sale | Rarely | Stops at technical yes |
| Solutions architect | Pre-sale and early design | Sometimes prototypes | Designs; FDE ships and owns the running system |
| Field application engineer | Hardware lifecycle | Sometimes SDK ports | Helps the customer succeed with an existing part |
| Customer success engineer | Post-launch | Light to moderate | Enables use of the existing product |
| Implementation / PS / SI | Post-sale | Light scripts | Configures what exists, often against a playbook |
| Consultant | Engagement-scoped | Rarely | Advice or billed project |
| Applied AI engineer | Product or portfolio | Yes, often in vendor systems | May advise many accounts; FDE goes deep on one outcome |
| Palantir Echo | Embedded engagement | Sometimes | Owns why/what; Delta owns how |
| Internal FDE | Buyer-side | Yes | Absorbs vendor work and keeps the system alive after exit |

CRV’s hiring guide: production-code ownership separates FDEs from solutions architects, sales engineers, and customer success. First Round: if the founder wants the FDE to close deals or run demos, they probably want someone closer to sales. [First Round](https://review.firstround.com/so-you-want-to-hire-a-forward-deployed-engineer/)

## Historical ancestors

IBM systems engineering, created 5 December 1960, is the strongest documented software ancestor. Field-originated products included CICS and JES2. Customer engineers maintained hardware on site. After 23 June 1969, IBM systems-engineering services were offered on a charge basis. [IBM Systems Journal, 1985](https://www.mirrorservice.org/sites/www.bitsavers.org/pdf/ibm/IBM_Systems_Journal/243/ibmsj2403a4C.pdf), [IBM 1969 letter](https://archive.computerhistory.org/resources/access/text/2014/06/102712825/102712825-05-01-acc.pdf)

| Ancestor | Customer-site presence | Product-company vendor | Productization loop |
| --- | --- | --- | --- |
| IBM customer engineer | Yes; hardware | Yes | Weak; field patches, not software product discovery |
| IBM systems engineer | Yes; programming and installation | Yes | Sometimes strong: CICS, HASP/JES2. Informal, often resisted by product divisions |
| Semiconductor / EDA FAE | Yes; design-in and debug | Yes | Medium; customer ideas can shape next parts. Success metric is a design win |
| NVIDIA DevTech | Yes; partner engineering teams | Yes | Medium-strong; job posts require feeding architecture and driver teams. Huang’s 2026 claim |
| SAP MaxAttention / Oracle ACS | Yes or sometimes | Yes | Best-practice or support loop around a mature estate |
| ThoughtWorks-style consulting | Yes | No; services firm | Methods and reputation, not a licensed platform |
| Japanese 客先常駐 / Indian onsite | Yes | Often no | Weak; customer or services firm usually owns the system |
| 1990s–2000s resident engineer | Yes | Yes | Usually support; occasional liaison to development |

SAP MaxAttention and Oracle ACS embed specialists around a mature estate. They share presence. They do not share Palantir’s claim that field work discovers the product. Microsoft’s 1997 on-site Enterprise Program Management and Premier Support offerings are the same class of embed. [Microsoft, 18 February 1997](https://news.microsoft.com/source/1997/02/18/microsoft-enhances-enterprise-services-with-expanded-on-site-offerings-and-support-by-service-partners/)

AMD’s 2009 oral history is the cleanest FAE primary source found here: six FAEs, quarterly retraining, and customers who gave ideas for new products. [AMD 2900](https://archive.computerhistory.org/resources/text/Oral_History/AMD_2900/102658341.05.01.pdf) NVIDIA DevTech is the closest current product-company analogue Huang named in 2026. DevTech integrates NVIDIA libraries into game engines and developer stacks. Palantir FDEs typically build operational workflows on customer data. [Morgan Stanley transcript](https://stockanalysis.com/stocks/nvda/transcripts/577830-morgan-stanley-technology-media-telecom-conference-2026/)

ThoughtWorks is a services firm. Its 2021 prospectus describes deeply embedded client relationships. Field lessons become methods and books. They do not automatically become a vendor product the next customer licenses. [Thoughtworks 424B4](https://www.sec.gov/Archives/edgar/data/1866550/000119312521274753/d215427d424b4.htm) Thoughtworks now posts Principal Forward-Deployed Engineer roles. That is 2020s title adoption.

The CICS first-customer record is disputed. IBM Redbook SG24-7952 names Virginia Light and Power. Grad’s oral history names Commonwealth Edison. Wikipedia cites Michigan Bell. Teach the disagreement. Full origin notes are in [01-origins-and-definition.md](01-origins-and-definition.md).

## Org placement

ICONIQ: people making actual code changes tend to sit in R&D; scoping, configuration, and change management often live in GTM. Ramp houses FDEs in engineering because the work feeds the roadmap. Anthropic places the function in GTM. Sankar says Palantir FDEs belong in product, not GTM. [ICONIQ](https://www.iconiq.com/growth/reports/the-fde-advantage-turning-deployment-into-compounding-value)

ElevenLabs, per ICONIQ, grew FDE from 12 to 60+ people in under a year and split forward deployed software engineers, deployment strategists, and solution engineers. It also pulls FDEs back once a problem class can be solved out of the box.

## Pricing

ICONIQ’s survey: 30% bundle FDEs into the subscription, 29% charge a separate professional-services fee, 25% run a hybrid. 65% of FDEs receive variable pay, average 73/27 base-to-variable, often tied to retention or renewal.

Operator anecdotes, not market rates:

- An early-stage AI company: $40–45K annual contract with one week of FDE support bundled.
- A legacy public enterprise AI company: $500K for a six-month land pilot, pursuing only use cases that can show 10× financial impact.
- A public infrastructure company: hourly FDE billing, up to $10K per day.

ICONIQ’s diagnosis: without attribution, companies price access, time, or capacity rather than outcomes.

## Margin

a16z’s services-led growth argument: trade near-term margin for a moat. Sequoia’s “Services: The New Software” argues the next giant company may sell the work rather than the tool. [Sequoia](https://sequoiacap.com/article/services-the-new-software)

The opposite risk: custom effort per customer does not decline. Then the company is a consultancy with a software multiple. F-Prime’s Rocio Wu: if every deal needs bespoke engineering, the company has a consultancy with a logo. Her 30–40% rule is a heuristic: if that share of deployments needs significant FDE effort, the problem is product design. [F-Prime](https://www.fprimecapital.com/blog/the-uncomfortable-truth-about-fdes/). Marc Andrusko: copycats that keep only the embedded-engineer part become “Accenture for X with a nicer front-end.” [a16z](https://a16z.com/the-palantirization-of-everything/)

Palantir’s 2020 prospectus is the filing evidence that the bet can work and is expensive while it works. 2019 contribution margin 21%; Q2 2020 contribution margin 55%. In 2019, Acquire-phase customers produced $0.6 million of revenue and a $65.4 million contribution loss; Expand-phase customers ran at (43)%; Scale-phase customers ran at 55%. Palantir said it may keep allocating FDEs to an account even if those allocations reduce contribution margin in the short term. Contribution margin, not gross margin, is the right lens for FDE economics because deployment and sales costs sit in both cost of revenue and sales and marketing. [424B4](https://www.sec.gov/Archives/edgar/data/1321655/000119312520258493/d904406d424b4.htm)

Later company margins: FY2025 gross margin 82% and contribution margin 66%; Q1 2026 GAAP gross margin 87% and contribution margin 73%; Q2 2026 adjusted gross margin 86%. No filing breaks out FDE-unit margin. Do not teach 86–87% as an FDE margin. [FY2025 10-K](https://investors.palantir.com/files/2025+FY+PLTR+10-K.pdf), [Q1 2026 10-Q](https://investors.palantir.com/files/2026%20Q1%20PLTR%2010-Q.pdf), [Q2 2026 transcript](https://www.fool.com/earnings/call-transcripts/2026/08/10/palantir-pltr-q2-2026-earnings-call-transcript/)

Qureshi’s later 80% gross-margin comparison with Accenture is directionally consistent with a services-to-product pivot. Use filings for any number that will be taught as fact.

WSJ, 13 October 2025, reported VC concern that “Adding embedded engineers on top causes margins to tighten quickly.” The live article still paywalls after the lede. Page JSON automated bullets say FDE use “can lower gross margins by about 10% for startups compared with those not using them.” That bullet is not a filing and not a measured market rate. [WSJ](https://www.wsj.com/articles/ai-startups-have-a-new-old-secret-weapon-forward-deployed-engineers-d18ee609)

## Capital committed in 2026

Public announcements, not audited spend:

- OpenAI Deployment Company: >$4 billion initial investment
- Microsoft Frontier Company: $2.5 billion
- AWS FDE: $1 billion
- Anthropic Frontier Academy: $100 million training commitment
- Ode: TechCrunch reported a $1.5 billion implementation company

Forrester and Tunguz produced overlapping “arms race” totals around $9–10 billion. Treat those as journalist/analyst aggregations of announced commitments.

## Reading rule

If custom effort per customer is not declining, the model is masking a product problem. Time-box embedding, retain IP, and measure whether the next deployment needs fewer engineer-months than the last.
