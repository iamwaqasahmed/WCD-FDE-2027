# Executive brief

Research date: 30 December 2026.

## The claim the evidence supports

A forward deployed engineer is a software engineer who works inside a customer’s environment, on the customer’s data and workflows, and is accountable for a production outcome. Wikipedia’s current definition: a customer-facing software engineer who works for a company that makes a product and helps implement that product within a client company, often alongside the client's employees for a defined period of time. The phrase is borrowed from U.S. military usage. IDC, Gartner, Forrester, OpenAI, Salesforce, and the 2026 preprints do not use one shared definition. Sources are collected in [21-definition-source-atlas.md](21-definition-source-atlas.md). [Wikipedia](https://en.wikipedia.org/wiki/Forward_Deployed_Engineer), [IDC](https://www.idc.com/resource-center/definitions/what-is-forward-deployed-engineering/)

The title is unstable. The same three letters now cover platform deployment, lab implementation, application integration, billable professional services, consulting, and some pre-sale technical work. Org placement changes the job: Palantir Deltas sit in Business Development; Databricks FDEs are billable professional services; Salesforce FDE posts sit in Sales; Harvey’s “Forward Deployed” finance seats are domain jobs, not software-engineering jobs. A useful test, drawn from Palantir, OpenAI, Ramp, and practitioner writing, has four parts:

1. The engineer writes or substantially owns production code.
2. The work happens against the customer’s real systems and data.
3. Success is a customer outcome and adoption.
4. Repeated field patterns are supposed to become product, platform, or playbook.

If the fourth condition is missing, Palantir alumni and later critics argue the work is consulting or sales engineering under a newer name. Ted Mabrey, [Sorry, that isn't an FDE](https://tedmabrey.substack.com/p/sorry-that-isnt-an-fde). Shyam Sankar, Stratechery, 29 October 2026: “there’s no way of metabolizing the pain the FDEs are experiencing into product, if you don’t have that, you don’t have FDE — it’s just sparkling sales engineering.” [Stratechery](https://stratechery.com/2026/an-interview-with-palantir-cto-shyam-sankar-about-the-ai-religious-war/)

Sankar’s more important claim is structural: “it’s a product strategy, not a role.” He said that if “your customer set exists on some power law,” “you have to go from specific to general.” He also said: “forward-deployed engineers are not part of your go-to-market organization, they are part of your product organization.” [Same interview](https://stratechery.com/2026/an-interview-with-palantir-cto-shyam-sankar-about-the-ai-religious-war/)

## Why demand rose

Enterprise AI created a deployment gap. Models can demo well and still fail against messy data, undocumented workflows, identity systems, and regulated processes. Colin Jarvis, OpenAI, 22 October 2026: the team exists to close “the distance between what models appear capable of and what people can reliably use.” Success, he writes, is making the team obsolete for a class of problem. [What FDE means at OpenAI](https://openai.com/index/forward-deployed-engineering-means/)

Labor-market series all point up. They measure different things:

| Series | What it counted | Dated figure |
| --- | --- | --- |
| Lightcast, U.S. | FDE postings | ~200 in 2024; ~1,200 in 2025; >5,200 in Jan–Jul 2026. [Lightcast, 15 Sep 2026](https://lightcast.io/resources/blog/forward-deployed-engineer-ai-job) |
| Lightcast via CNBC | U.S. FDE postings | >7,300 in Jan–Sep 2026; median advertised salary $195,456. Deloitte 872, Accenture 688, Google 499, KPMG 447. [CNBC, 15 Oct 2026](https://www.cnbc.com/2026/10/15/aws-anthropic-racing-to-deploy-army-of-specialized-ai-engineers.html) |
| Revelio Labs | New global FDE postings | >60-fold since January 2025; >7,500 new postings in October 2026; Deloitte >400 new postings per month in 2026. [Revelio, 22 Dec 2026](https://www.reveliolabs.com/news/tech/forward-deployed-engineer-jobs-salary) |
| LinkedIn Economic Graph | Share of U.S. AI postings | Forward deployed was ~0% of AI posts in 2023 and 7.3% in 2026, third among AI occupations. The 30 Dec 2026 PDF text extract prints “third most common” and does not print 7.3%. That share is chart-derived. [The AI Talent Divide, Aug 2026](https://delivery-p143253-e1476319.adobeaemcloud.com/adobe/assets/urn:aaid:aem:81d35729-ba25-4ecd-9365-146d22005a2b/original/as/The_AI_Talent_Divide_2026.pdf) |

The surprise in the 2026 data is not that labs hired. It is that consulting firms became the largest individual advertisers. That fact changes the meaning of the boom: much of the titled demand is implementation capacity, not Palantir-style product discovery.

Capital followed. In 2026 OpenAI launched the Deployment Company with more than $4 billion and an agreement to acquire Tomoro; DeployCo later described Tomoro as a recent acquisition. UK filings opened on 30 December 2026 show OpenAI Group PBC as Tomoro AI Ltd’s majority shareholder after September 2026 transfers, and Northslope’s UK subsidiary accounts say the U.S. parent was acquired by The OpenAI Deployment Company in September 2026 ([OpenAI, 11 May](https://openai.com/index/openai-launches-the-deployment-company/), [DeployCo, 8 July](https://deploy.co/news/the-openai-deployment-company-to-acquire-northslope), [Tomoro filings](https://find-and-update.company-information.service.gov.uk/company/15208678/filing-history), [Northslope filings](https://find-and-update.company-information.service.gov.uk/company/16442878/filing-history)). Anthropic’s Ode brand launched 15 July, after a May joint-venture announcement and the Fractional AI acquisition ([Ode, 15 July](https://www.ode.com/press/anthropic-blackstone-and-hellman-friedman-introduce-ode-with-anthropic-an-enterprise-ai-services-firm)). AWS committed $1 billion ([AWS, 30 June](https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers)). Microsoft announced Frontier Company: $2.5 billion and 6,000 experts, explicitly “beyond” the FDE label ([Microsoft, 2 July](https://blogs.microsoft.com/blog/2026/07/02/microsoft-frontier-company-ai-engineering-that-amplifies-and-protects-your-intelligence/)). Anthropic later committed $100 million to train 10,000 Frontier Deployed Engineers by the end of 2027 ([Anthropic, 2 October](https://www.anthropic.com/news/claude-frontier-academy)).

## What the work actually is

Named practitioner accounts converge on a sequence that job ads often hide:

1. Negotiate access. Sarah Constantin: it is often easier to make a multi-million-dollar sale than to get the data. [The Great Data Integration Schlep](https://sarahconstantin.substack.com/p/the-great-data-integration-schlep)
2. Learn the undocumented workflow. Nabeel Qureshi: FDE work is capturing tacit process knowledge, then building against it. [Reflections on Palantir](https://nabeelqu.co/reflections-on-palantir)
3. Ship a production slice, then decide what to generalize. Ramp’s Leo Mehr: “always be scoping,” then generalize or accept an octopus of one-off tentacles. [Ramp](https://engineering.ramp.com/post/forward-deployed-engineering)
4. Leave the customer able to run the system. AWS writes this as observers, then co-builders, then autonomous operators. Gartner writes it as exit and independence. [AWS](https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers), [Gartner, 29 Sep 2026](https://www.gartner.com/en/newsroom/press-releases/2026-09-29-gartner-predicts-70-percent-of-enterprises-will-abandon-agentic-ai-built-by-vendor-forward-deployed-engineering-by-2028)

Gergely Orosz’s November 2026 update is the necessary correction to the heroic version: at most companies, platform contribution “rarely happens,” and many 2026 roles look like an “AI-pilled solutions architect + product engineer combo.” [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers)

## What remains unproven

Public case studies are mostly company-reported. CNBC’s October 2026 survey of deployments concluded that available evidence “falls short of confirmation”: some projects show productivity gains, not independently verified financial returns. Later 2026 named cases still mostly publish time-to-production, usage, or identified savings. Centrus later said most of its ~$300 million Palantir savings were still ahead, while also saying some identified savings helped schedule. USDA’s $4.4 billion five-day figure is program disbursement, not an audited Palantir effect. [CNBC](https://www.cnbc.com/2026/10/15/aws-anthropic-racing-to-deploy-army-of-specialized-ai-engineers.html), [18-case-studies-and-outcome-evidence.md](18-case-studies-and-outcome-evidence.md), [24-additional-deployment-cases.md](24-additional-deployment-cases.md)

The rare independent test is the NHS Federated Data Platform. NHS England later said before/after benefit figures cannot support cause-and-effect conclusions. The Health Foundation’s OPTICA analysis did not find the delayed-discharge gains claimed in published case studies. Foxglove FOI work found that 13 of 41 trusts on the Inpatient Care Coordination Solution module delivered fewer operations. By December 2026, NHS England’s uptake and benefits pages had been removed pending review. Live case-study pages still carry older benefit stories and say those stories have not been verified or quality assured by NHS England. [OSR](https://osr.statisticsauthority.gov.uk/news/nhs-england-federated-data-platform-fdp-presentation-and-communication-of-information-and-performance-metrics/), [Health Foundation](https://www.health.org.uk/sites/default/files/2026-07/Results%20from%20a%20descriptive%20analysis%20of%20the%20relationship%20between%20adoption%20of%20OPTICA%20and%20delayed%20discharge%20from%20hospital.pdf), [Foxglove](https://www.foxglove.org.uk/2026/06/17/nhs-england-palantir-delivering-benefit-nhs/), [OSR, 1 Dec 2026](https://osr.statisticsauthority.gov.uk/wp-content/uploads/sites/3/2026/12/Letter_Ed_Humpherson_to_Rob_Thompson_communicating_changes_FDP_figures.pdf)

Gartner predicts that by 2028, 70% of enterprises will abandon agentic AI built by vendor FDE, and that through 2028 less than 20% of FDE engagements will turn recurring needs into core product. Those are forecasts, not measured outcomes. They are still the clearest buyer-side warning in the public record.

Palantir’s later company margins — 82% gross in FY2025, 87% GAAP gross in Q1 2026 — show that the original model can reach software economics after a platform exists. They are not FDE-unit margins. Copying the field motion without a productization path copies the cost.

SEC filings are uneven. Palantir’s FY2025 10-K omits the FDE title and uses embed language. Salesforce’s FY2026 10-K defines FDEs as embedded Agentforce engineers; the Q3 FY2027 10-Q does not repeat it. Earnings calls can use the title when the periodic report does not. A filing mention is not a headcount. Inventory: [27-sec-filings-and-earnings-transcripts.md](27-sec-filings-and-earnings-transcripts.md).

No ILO, OECD, or national statistical office publishes an FDE employment stock. O*NET 31.1, the 2018 SOC, ESCO, ISCO-08, Canada NOC 2026, Singapore SSOC 2024, and the UK SOC 2020 coding index still omit the title. China now has draft group and provincial competency texts; those drafts are not national licences. Posting growth is not a headcount. Singapore’s 2027 Shortage Occupation List names Forward Deployed Engineer for Employment Pass points. That listing is an immigration signal, not a census. As of 30 December 2026 the public SOL HTML page still showed the November 2025 list and did not name FDE. Pay series also disagree: Levels.fyi U.S. median total compensation $230,000 on 30 December 2026 is not Glassdoor’s US$140,616 FAQ estimate, Indeed’s $177,405 advertised base, or H-1B LCA offered base near $155,000–$161,000. Do not average them. Detail: [22-compensation-source-triangulation.md](22-compensation-source-triangulation.md).

## What later curriculum design must inherit from this research

Teach the function, then the title. Teach data-access politics, production ownership, evaluation, handover, and the productization loop. Teach students to read a posting for code ownership, customer-site work, location, travel, pay, and whether field learning can reach the product. Live ATS pages can disagree on the same requisition. Teach the critiques: title inflation, dependency, travel, representation, and contested customers. Do not teach Palantir’s model as the only legitimate form, and do not treat 2026 course sites as primary sources.

The research implication in one sentence: the scarce skill is entering an unfamiliar organization, finding the real workflow, shipping a system that holds up in production, leaving the customer able to run it, and sending the reusable lesson back to a product team.
