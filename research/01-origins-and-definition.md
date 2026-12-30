# Origins and definition

## Working definition

Wikipedia (retrieved 30 December 2026) defines a forward-deployed engineer as a customer-facing software engineer who works for a product company and helps implement that product inside a client company, often alongside the client’s employees for a defined period. Responsibilities overlap with solutions architects, sales engineers, customer engineers, professional services engineers, systems integrators, and IT consultants. Source: [en.wikipedia.org/wiki/Forward_Deployed_Engineer](https://en.wikipedia.org/wiki/Forward_Deployed_Engineer).

That overlap is why the title is unstable. A curriculum should teach the **function**, then show how employers stretch the title.

A useful functional test, drawn from Palantir, OpenAI, Anthropic, Ramp, and practitioner writing:

1. The engineer writes or substantially owns production code.
2. The work happens in or against the customer’s real systems and data.
3. Success is a customer outcome and adoption, not a closed ticket or a won demo.
4. Repeated field patterns are supposed to become product, platform, or playbook.

If (4) is missing, several Palantir alumni argue the work is consulting with a new name. See Ted Mabrey, [Sorry, that isn't an FDE](https://tedmabrey.substack.com/p/sorry-that-isnt-an-fde), 20 September 2024, and Vinoo Ganesh in Latent Space, [The Rise of the Forward Deployed Engineer](https://latent.space/p/forward-deployed-engineer-best-practices/), 12 September 2026.

## Palantir’s internal model

### Dev, Delta, Echo

Palantir’s 8 April 2019 post, written from interviews by hiring manager Bruno Pontes Soares Rocha, is the primary public source:

- **Devs** (Software Engineers) build Foundry and Gotham. Focus: one capability, many customers.
- **Deltas** (Forward Deployed Software Engineers) deploy those platforms to customers. They sit in Business Development. Focus: one customer, many capabilities. Success is impact on the customer’s goal, for example reducing defects on a manufacturing line.
- “Delta” comes from early Business Development teams named after NATO phonetic letters.
- Deltas reject the consultant label because they deploy existing products, write production code, and stay with a long-term solution. Several say they contribute missing features back to the core platform, in coordination with product teams.

Source: [Dev versus Delta](https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87).

The non-engineering counterpart is the **Deployment Strategist**, internally **Echo**. Echoes go onsite, find the important problem, locate datasets, work with FDEs to integrate data, build workflows, train users, and present to executives. Travel on government Echo roles can be 25–75%. Source: [Palantir Deployment Strategist postings](https://jobs.lever.co/palantir?team=Echo).

Vinoo Ganesh, who later led Palantir’s Project Frontline rotation, describes the same split: Product Development built the platform; Business Development contained FDEs and Embedded Analysts / Deployment Strategists. Field insight reached the platform through relationships, not a formal process, until rotations were created. Source: [Latent Space, 12 September 2026](https://latent.space/p/forward-deployed-engineer-best-practices/).

### Day-to-day

Palantir’s 2 November 2020 post, [A Day in the Life of a Palantir Forward Deployed Software Engineer](https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1), profiles an FDSE configuring Gotham for a U.S. Department of Defense customer. The work includes data pipelines, access controls, workflow design, production incident response, and coordinating product, deployment, and customer teams. Embedding does not always mean physical co-location; that interview was conducted during remote work.

A 2021 recruiting post, [Who Wants to be a Delta?](https://blog.palantir.com/who-wants-to-be-a-delta-8d2ea948035), follows Chinemerem E. from fintech backend work into the Delta role.

Current Palantir FDSE postings still describe the job as resembling a startup CTO: small teams, end-to-end ownership, data wrangling, custom applications, and stakeholder work from engineers to executives. A New York commercial posting lists 1+ years of experience, travel up to 25%, and base pay of $135,000–$200,000 plus RSUs. Source: [Palantir FDSE, New York](https://jobs.lever.co/palantir/dab396d4-2f14-4796-aac0-0d82883dccf0).

Palantir also uses “AI FDE” as a **product** name in Foundry documentation: an agent that operates Foundry through conversation. Curriculum materials should distinguish the person from the agent. This distinction is recorded in a primary-source memo: [Forward Deployed Engineer — Primary-Source Record](https://carllee1983.github.io/FDE/docs/research/forward-deployed-engineer-sources.md).

## Disputed origin dates

The public record does not support a single founding date.

| Claim | Source | Status |
| --- | --- | --- |
| Shyam Sankar says he coined “forward deployed engineering” in 2007 after Alex Karp asked why French restaurants are good | Sankar, [The Primacy of Winning](https://www.piratewires.com/p/primacy-of-winning-shyam-sankar-palantir), Pirate Wires, 8 April 2024; retold by [The Register, 3 October 2026](https://www.theregister.com/channel/2026/10/03/palantirs-fondness-for-french-food-cooked-up-techs-latest-fad-forward-deployed-engineers/5300360) | First-person account. Independent contemporary confirmation of the 2007 date was not found in this research pass. |
| Science magazine calls Shyam Sankar and Asher Sinensky “forward-deployed engineers” at Palantir | John Bohannon, [Counterterrorism's New Tool: ‘Metanetwork’ Analysis](https://www.science.org/doi/10.1126/science.325_409), 24 July 2009 | Contemporary published use of the title. Wikipedia cites this as evidence Palantir used the title by 2009. |
| a16z dates the title recast to 2011 | Tom Hollands, [Forward-deployed Job Titles](https://a16z.com/forward-deployed-job-titles/), 27 January 2026 | Secondary. Useful as a VC narrative about “title arbitrage,” not as a founding document. |
| Fast Company also dates Palantir’s combined role to 2011 | [Fast Company, 13 May 2026](https://www.fastcompany.com/91541878/google-box-ceos-say-this-is-the-most-in-demand-job-in-tech) | Secondary. Conflicts with 2009–2010 public title use. |
| IDSA says Palantir put forth the practice and term “way back in 2006” | [IDSA issue brief](https://idsa.in/publisher/issuebrief/forward-deployed-engineering-and-ai-in-defence-operations) | Secondary. Compatible with the 2006 Karp conversation, not independent proof of the 2007 naming. |

Independent 2010 uses of the title, found in the Palantir origins pass:

- HuffPost, 10 June 2010: Trae Stephens as “Forward Deployed Engineer” running intelligence and defense deployments; Palantir “employs no sales-people.” [HuffPost](https://www.huffpost.com/entry/hot-party-cool-technologi_b_607043)
- TechCrunch, 25 June 2010: Shreyas Vijaykumar as Forward Deployed Engineer; Karp on having no sales team. [TechCrunch](https://techcrunch.com/2010/06/25/palantir-the-next-billion-dollar-company-raises-90-million/)
- WikiLeaks HBGary archive, July 2010: Stephens email signed “Palantir Technologies | Forward Deployed Engineer.” [WikiLeaks](https://www.wikileaks.org/hbgary-emails/emailid/4175)

These records do not independently confirm Sankar’s 2007 naming date. They do show the title was ordinary Palantir usage by mid-2010. A later contradiction: Stephens told Fortune in 2018 that “Titles were meaningless at Palantir. I was called a forward deployed engineer, but my job function was to manage the sales pipeline.” [Fortune](https://fortune.com/2018/06/06/trae-stephens-founders-fund/)
| Pragmatic Engineer dates the FDSE / Delta role to the early 2010s | Gergely Orosz, [What are Forward Deployed Engineers](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers), 12 August 2025 | Secondary synthesis. |
| Until about 2016 Palantir had more FDEs than core software engineers | Orosz, citing the Foundry launch and later productization | Widely repeated. Treat as reported industry history, not a filing. |

The French-restaurant story is now standard origin lore: waitstaff are part of the kitchen, so delivery is part of the product. Sankar’s version: FDEs “embed alongside our customers and work to ensure our software solves their problem and not some proxy for their problem.” Investors, he writes, thought the services-like role would depress software margins.

## How Foundry emerged from field work

Nabeel Qureshi, an FDE at Palantir from 2015 to 2023, describes the product loop in [Reflections on Palantir](https://nabeelqu.co/reflections-on-palantir), 15 October 2024:

- FDEs typically worked onsite 3–4 days a week.
- They learned manufacturing, healthcare, intelligence, and aerospace processes, then built software against those processes.
- Product engineers productized the cruft: Magritte for ingestion, Contour for visualization, Workshop for quick web apps.
- Foundry, he writes, later drove more than half of company revenue. He cites 80% gross margins in 2023, versus Accenture at 32%, as evidence of a services-to-product pivot.
- His first engagement was Airbus in Toulouse, living there for a year and working on the A350 line. He describes the software as “Asana, but for building planes,” and says it helped 4× the manufacturing pace. That outcome claim is his account, not an independent audit.
- Data integration was the real work: access negotiation, cleaning, and security controls. Politics around data ownership could consume an entire 8–12 week pilot.
- New hires were sent *Impro*, *The Looming Tower*, *Interviewing Users*, *Getting Things Done*, and an early draft of *Principles*.

Bob McGrew, former Palantir research lead and later OpenAI chief research officer, told Y Combinator that FDEs act as product discovery: they fill the gap between the product and the user, then the product team generalizes. He also says that if a company can scale a standard product to every customer, it should not adopt the FDE strategy. Source: [The FDE Playbook for AI Startups](https://www.youtube.com/watch?v=Zyw-YA0k3xo).

## Adjacent historical roles

The work is older than the title.

- **Field application engineers** in semiconductors and EDA embedded with customers to integrate components and tools. A Pragmatic Engineer commenter made this comparison in August 2025.
- **Implementation engineers, systems integrators, and professional-services engineers** at IBM, SAP, Oracle, Salesforce, and consulting firms did customer-site delivery for decades. The Register’s October 2026 piece quotes SI executives saying they “have been doing FDE for a long time.”
- **ThoughtWorks-style consulting** is cited on Hacker News as similar embedded implementation work, with less product-feedback machinery.
- **Solutions engineers and sales engineers** are usually pre-sale. FDEs are usually post-sale or full-lifecycle. Titles blur in practice.
- **IBM systems engineers (from 1960), SAP MaxAttention, and Oracle Advanced Customer Support** are older “vendor engineer in the customer’s building” programs. They share the surface of FDE and differ in product-discovery ambition.

The full adjacent-role matrix, GTM placement, and economics debate is in [15-adjacent-roles-gtm-and-economics.md](15-adjacent-roles-gtm-and-economics.md).
- Palantir’s AIP **bootcamps** are a later go-to-market form of the same idea: customers build a use case on their own data with Palantir engineers in one to five days. Source: [Palantir AIP Bootcamp](https://www.palantir.com/platforms/aip/bootcamp/).

## Title variants a curriculum should recognize

| Title | Typical meaning in 2026 sources |
| --- | --- |
| Forward Deployed Engineer (FDE) | Industry shorthand |
| Forward Deployed Software Engineer (FDSE) | Palantir’s formal engineering title |
| Delta | Palantir internal name for FDSE |
| Echo / Deployment Strategist | Palantir customer-problem and adoption role |
| Forward Deployed AI Engineer | Palantir and others; LLM workflow deployment |
| Applied AI Engineer | Often overlapping; Anthropic places FDEs on Applied AI |
| Agent Engineer | Sierra’s name for customer-facing agent builders |
| AI Outcome Customer Engineer | Google Cloud bridge between pre-sale and FDE delivery |
| Forward Deployed Software Engineer vs FDE at OpenAI | Primary-source memo distinguishes ownership vs reusable platform work; verify live postings |
| Frontier Deployed Engineer | Anthropic Academy’s training title |
| Internal FDE | Enterprise employees doing the same embedding inside their own company |

## What “forward deployed” does not automatically mean

- Physical presence is common, not universal. PostHog describes a remote, async FDE experiment. Many posts say 20–50% travel.
- The engineer is not necessarily quota-carrying. a16z’s Joe Schmidt advises against putting implementation leads on quota.
- The role is not automatically more prestigious than product engineering. WSJ reporting in March 2026 found many engineers still see it as less glamorous.
- Palantir’s 2020 S-1 and 2020 10-K do use “forward deployed engineers (‘FDEs’)” and describe travel to Afghanistan and the industrial Midwest. The FY2025 10-K still describes embedding with users, but a text search of the extracted filing did not find the FDE acronym. That is a disclosure shift, not proof the role disappeared. Sources: [S-1](https://www.sec.gov/Archives/edgar/data/1321655/000119312520230013/d904406ds1.htm), [2020 10-K](https://www.sec.gov/Archives/edgar/data/1321655/000119312521060650/d65934d10k.htm), [FY2025 10-K](https://investors.palantir.com/files/2025+FY+PLTR+10-K.pdf).

## Additional origin evidence from the Palantir pass

Bloomberg’s 2011 profile already treated FDEs as Palantir’s substitute for traditional salespeople and identified Sankar as director of those engineers. [Bloomberg archive](https://web.archive.org/web/20200922010507/https://www.bloomberg.com/news/articles/2011-11-22/palantir-the-war-on-terrors-secret-weapon). Forbes in 2013 described forward-deployed engineers crawling, tagging, and integrating customer data. [Forbes](https://www.forbes.com/sites/andygreenberg/2013/08/14/agent-of-intelligence-how-a-deviant-philosopher-built-palantir-a-cia-funded-data-mining-juggernaut/). *New York* magazine in 2020 quoted Maj. Gen. John Toolan on Palantir engineers in Afghanistan and described FDEs as a mobile sales force. [New York](https://nymag.com/intelligencer/2020/09/inside-palantir-technologies-peter-thiel-alex-karp.html).

Thiel’s *Zero to One* says Palantir “doesn’t employ anyone separately tasked with selling its product.” In 2015 he said Palantir’s challenge was “how to effectively integrate the product side with the consulting side.” Sources: [Zero to One PDF](https://ia800702.us.archive.org/0/items/zero-to-one-peter-thiel-and-blake-masters/Zero%20to%20One%20-%20Peter%20Thiel%20and%20Blake%20Masters.pdf), [QDaily](https://www.qdaily.org/en/articles/10317/). The 2020 S-1 later disclosed an account-based sales force of about 3% of headcount.

Sankar’s *Mobilize* publisher bio says he created Palantir’s FDE model. The foreword excerpt says the approach “was initially reviled by investors but has now been adopted by many technology companies.” [Mobilize](https://www.simonandschuster.com/books/Mobilize/Shyam-Sankar/9798895655160), [Everand excerpt](https://www.everand.com/book/1000054160/Mobilize-How-to-Reboot-the-American-Industrial-Base-and-Stop-World-War-III).

Secondary summaries claim *The Technological Republic* explains FDE, Delta, and Echo. The official Penguin sample and a third-party PDF grepped in this pass did not surface those terms. Treat book-specific FDE claims as unverified unless a fuller authorized text is checked. [Penguin sample](https://cdn.penguin.co.uk/dam-assets/books/9781847928528/9781847928528-sample.pdf).

Hacker News already treated the title as branding in 2014 and 2016. [HN 2014](https://news.ycombinator.com/item?id=8332583), [HN 2016](https://news.ycombinator.com/item?id=11647671).

Unverified or weakly sourced claims from this pass: Sankar as employee #13; Mark Scianna’s Kandahar anecdote; “more FDEs than product engineers until 2016” as a filing-backed fact; Fast Company’s claim that FDEs made up about half of Palantir’s workforce.
