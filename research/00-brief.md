# Brief

Research snapshot: **30 December 2026**. This is the short evidence read. Detail, disagreements, and source grades live in the topical files. The full source list is in [07-sources.md](07-sources.md).

## What the evidence supports

A forward deployed engineer is a software engineer who works inside a customer’s environment, on the customer’s data and workflows, and is accountable for a production outcome. The phrase is borrowed from U.S. military usage. Wikipedia’s current sentence is one definition among many. IDC says the label has outrun a single working definition. IDC, Gartner, Forrester, OpenAI, Salesforce, Cognizant, and the 2026 preprints do not share one boundary. [Wikipedia](https://en.wikipedia.org/wiki/Forward_Deployed_Engineer), [IDC](https://www.idc.com/resource-center/definitions/what-is-forward-deployed-engineering/)

The title is unstable. The same three letters now cover platform deployment, lab implementation, application integration, billable professional services, consulting, and some pre-sale technical work. Org placement changes the job more than the title does. Palantir Deltas sat in Business Development in 2019. Databricks FDEs are billable professional services. Salesforce FDE posts sit in Sales. Harvey’s “Forward Deployed” finance seats are domain jobs.

A useful teaching test, drawn from Palantir, OpenAI, Ramp, and practitioner writing, has four parts:

1. The engineer writes or substantially owns production code.
2. The work happens against the customer’s real systems and data.
3. Success is a customer outcome and adoption.
4. Repeated field patterns are supposed to become product, platform, or playbook.

If the fourth condition is missing, Palantir alumni and later critics argue the work is consulting or sales engineering under a newer name. Ted Mabrey: copying the form without the function. [Sorry, that isn't an FDE](https://tedmabrey.substack.com/p/sorry-that-isnt-an-fde). Shyam Sankar, Stratechery, 29 October 2026: “there’s no way of metabolizing the pain the FDEs are experiencing into product, if you don’t have that, you don’t have FDE — it’s just sparkling sales engineering.” Sankar also said FDE is “a product strategy, not a role,” and that FDEs belong in the product organization. Those are first-person claims. [Stratechery](https://stratechery.com/2026/an-interview-with-palantir-cto-shyam-sankar-about-the-ai-religious-war/)

## Why demand rose

Enterprise AI created a deployment gap. Models can demo well and still fail against messy data, undocumented workflows, identity systems, and regulated processes. Colin Jarvis, OpenAI, 22 October 2026: the team exists to close “the distance between what models appear capable of and what people can reliably use.” Success, he writes, is making the team obsolete for a class of problem. [What FDE means at OpenAI](https://openai.com/index/forward-deployed-engineering-means/)

Labor-market series all point up. They measure different things. Do not average them.

| Series | What it counted | Dated figure |
| --- | --- | --- |
| Lightcast, U.S. | FDE postings | ~200 in 2024; ~1,200 in 2025; >5,200 in Jan–Jul 2026. [Lightcast, 15 Sep 2026](https://lightcast.io/resources/blog/forward-deployed-engineer-ai-job) |
| Lightcast via CNBC | U.S. FDE postings | >7,300 in Jan–Sep 2026; median advertised salary $195,456. Deloitte 872, Accenture 688, Google 499, KPMG 447. [CNBC, 15 Oct 2026](https://www.cnbc.com/2026/10/15/aws-anthropic-racing-to-deploy-army-of-specialized-ai-engineers.html) |
| Revelio Labs | New global FDE postings | >60-fold since January 2025; >7,500 new postings in October 2026; Deloitte >400 new postings per month in 2026. [Revelio, 22 Dec 2026](https://www.reveliolabs.com/news/tech/forward-deployed-engineer-jobs-salary) |
| LinkedIn Economic Graph | Share of U.S. AI postings | Forward deployed was ~0% of AI posts in 2023 and 7.3% in 2026, third among AI occupations. The 30 Dec 2026 PDF text extract prints “third most common” and does not print 7.3%. That share is chart-derived. [The AI Talent Divide, Aug 2026](https://delivery-p143253-e1476319.adobeaemcloud.com/adobe/assets/urn:aaid:aem:81d35729-ba25-4ecd-9365-146d22005a2b/original/as/The_AI_Talent_Divide_2026.pdf) |

The surprise in the 2026 data is that consulting firms became the largest individual advertisers. Much of the titled demand is implementation capacity, not Palantir-style product discovery.

Capital followed. OpenAI launched the Deployment Company with more than $4 billion and later closed Tomoro and Northslope acquisitions, confirmed by UK filings. Anthropic launched Ode on 15 July, after a May joint-venture announcement and the Fractional AI acquisition. AWS committed $1 billion. Microsoft announced Frontier Company: $2.5 billion and 6,000 experts, explicitly “beyond” the FDE label. Anthropic committed $100 million to train 10,000 Frontier Deployed Engineers by the end of 2027. [OpenAI](https://openai.com/index/openai-launches-the-deployment-company/), [AWS](https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers), [Microsoft](https://blogs.microsoft.com/blog/2026/07/02/microsoft-frontier-company-ai-engineering-that-amplifies-and-protects-your-intelligence/), [Anthropic](https://www.anthropic.com/news/claude-frontier-academy)

## What the work actually is

Named practitioner accounts converge on a sequence that job ads often hide:

1. Negotiate access. Sarah Constantin: it is often easier to make a multi-million-dollar sale than to get the data. [The Great Data Integration Schlep](https://sarahconstantin.substack.com/p/the-great-data-integration-schlep)
2. Learn the undocumented workflow. Nabeel Qureshi: FDE work is capturing tacit process knowledge, then building against it. [Reflections on Palantir](https://nabeelqu.co/reflections-on-palantir)
3. Ship a production slice, then decide what to generalize. Ramp’s Leo Mehr: “always be scoping,” then generalize or accept an octopus of one-off tentacles. [Ramp](https://engineering.ramp.com/post/forward-deployed-engineering)
4. Leave the customer able to run the system. AWS writes this as observers, then co-builders, then autonomous operators. Gartner writes it as exit and independence. [AWS](https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers), [Gartner, 29 Sep 2026](https://www.gartner.com/en/newsroom/press-releases/2026-09-29-gartner-predicts-70-percent-of-enterprises-will-abandon-agentic-ai-built-by-vendor-forward-deployed-engineering-by-2028)

Gergely Orosz’s November 2026 update is the necessary correction: at most companies, platform contribution “rarely happens,” and many 2026 roles look like an “AI-pilled solutions architect + product engineer combo.” [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers) Named weeks disagree. Path A product-scout FDE and Path B outcomes FDE are different jobs under one title. See [03-the-work.md](03-the-work.md).

## What remains unproven

Public case studies are mostly company-reported. CNBC concluded that available evidence “falls short of confirmation” of independently verified financial returns. The rare independent test is the NHS Federated Data Platform. NHS England later said before/after benefit figures cannot support cause-and-effect conclusions. The Health Foundation’s OPTICA analysis did not find the delayed-discharge gains claimed in published case studies. [CNBC](https://www.cnbc.com/2026/10/15/aws-anthropic-racing-to-deploy-army-of-specialized-ai-engineers.html), [OSR](https://osr.statisticsauthority.gov.uk/news/nhs-england-federated-data-platform-fdp-presentation-and-communication-of-information-and-performance-metrics/), [Health Foundation](https://www.health.org.uk/sites/default/files/2026-07/Results%20from%20a%20descriptive%20analysis%20of%20the%20relationship%20between%20adoption%20of%20OPTICA%20and%20delayed%20discharge%20from%20hospital.pdf)

Gartner predicts that by 2028, 70% of enterprises will abandon agentic AI built by vendor FDE, and that through 2028 less than 20% of FDE engagements will turn recurring needs into core product. Those are forecasts. [Gartner, 29 Sep 2026](https://www.gartner.com/en/newsroom/press-releases/2026-09-29-gartner-predicts-70-percent-of-enterprises-will-abandon-agentic-ai-built-by-vendor-forward-deployed-engineering-by-2028)

Palantir’s later company margins — 82% gross in FY2025, 87% GAAP gross in Q1 2026 — show that the original model can reach software economics after a platform exists. They are not FDE-unit margins. Copying the field motion without a productization path copies the cost.

No ILO, OECD, or national statistical office publishes an FDE employment stock. No official occupation code names the title. Singapore’s 2027 Shortage Occupation List is an immigration signal. Posting growth is not a headcount. Earnings calls can use the FDE title when the periodic report does not. A filing mention is not a headcount. Pay series disagree. Levels.fyi U.S. median total compensation $230,000 on 30 December 2026 is not Glassdoor’s US$140,616 FAQ estimate, Indeed’s $177,405 advertised base, or H-1B LCA offered base near $155,000–$161,000.

## What a course must inherit

Teach the function, then the title. Teach data-access politics, production ownership, evaluation, handover, and the productization loop. Teach students to read a posting for code ownership, customer-site work, location, travel, pay, and whether field learning can reach the product. Teach the critiques: title inflation, dependency, travel, representation, and contested customers. Do not teach Palantir’s model as the only legitimate form. Do not treat 2026 course sites as primary sources.

The scarce skill is entering an unfamiliar organization, finding the real workflow, shipping a system that holds up in production, leaving the customer able to run it, and sending the reusable lesson back to a product team.

## How to read the rest

| File | Question |
| --- | --- |
| [01-what-fde-is.md](01-what-fde-is.md) | What is the job, where did the title come from, and which seats share the letters? |
| [02-employers-and-markets.md](02-employers-and-markets.md) | Who hires, how do models differ, and how does the title travel? |
| [03-the-work.md](03-the-work.md) | What does the work require, and what constraints appear when engineers embed? |
| [04-demand-pay-and-outcomes.md](04-demand-pay-and-outcomes.md) | What do demand, pay, and public outcomes actually measure? |
| [05-critiques-education-and-limits.md](05-critiques-education-and-limits.md) | Where does the model fail, and what training already exists? |
| [06-curriculum-implications.md](06-curriculum-implications.md) | What must later curriculum design take from this research? |
| [07-sources.md](07-sources.md) | Which sources were used, and which claims conflict? |

Job posts, salary pages, and hiring counts are dated snapshots. Re-open the live page before teaching a number.
