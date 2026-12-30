# Origins and definition

## Working definition

Wikipedia: “A forward-deployed engineer (FDE), also called a forward-deployed software engineer (FDSE), is a customer-facing software engineer who works for a company that makes a product and helps implement that product within a client company, often working alongside the client's employees for a defined period of time.” Responsibilities overlap with solutions architects, sales engineers, customer engineers, professional services engineers, systems integrators, and information technology consultants. [Wikipedia](https://en.wikipedia.org/wiki/Forward_Deployed_Engineer)

That Wikipedia sentence is one definition among many. IDC says the FDE label “has outrun a single working definition.” Gartner, Forrester, OpenAI, Salesforce, Cognizant, and the 2026 preprints each draw the boundary differently. Wiktionary defines FDE as an engineer who helps customers implement and use systems they buy, and lists sales engineer and field application engineer as near-synonyms. Merriam-Webster has no FDE entry. Gartner’s public IT glossary has no FDE entry. Baidu USA uses Forward Deployment Engineer for a seat that will not write production-grade code from scratch. AWS legal terms allow FDE work remotely. The multi-source atlas is [21-definition-source-atlas.md](21-definition-source-atlas.md).

That overlap is why the title is unstable. Teach the function first.

A four-part functional test:

1. Production code ownership.
2. Work against the customer’s real systems and data.
3. Success measured as customer outcome and adoption.
4. A path from repeated field patterns into product, platform, or playbook.

OpenAI’s public FAQ adds a fifth, lab-specific condition: “If it can already be done with existing AI capabilities, an FDE typically isn’t needed.” Asked whether FDEs provide professional services, the FAQ answers: “No. FDEs are customer-facing engineers who work alongside professional service partners to solve problems at the frontier of AI.” [OpenAI FDE](https://openai.com/business/forward-deployed-engineering/)

Sankar’s October 2026 formulation is the cleanest strategic definition. The live Stratechery interview, opened 30 December 2026: “it’s a product strategy, not a role.” He said that if a product “exists on some Gaussian distribution of features,” the firm can “average the signal across my thousands of customers and decide what to build next”; if “your customer set exists on some power law,” “you have to go from specific to general.” He also said: “forward-deployed engineers are not part of your go-to-market organization, they are part of your product organization.” On copycats: “there’s no way of metabolizing the pain the FDEs are experiencing into product, if you don’t have that, you don’t have FDE — it’s just sparkling sales engineering.” He also said: “For 17 years I was maligned as the person ruining Palantir because I created this horrible concept of the FDE,” and “there are probably five people in the history of Palantir who know enough about the strategy to actually recreate it anywhere else.” Those are first-person claims, not a census. [Stratechery, 29 Oct 2026](https://stratechery.com/2026/an-interview-with-palantir-cto-shyam-sankar-about-the-ai-religious-war/)

## Palantir’s internal model

Palantir’s 8 April 2019 post remains the primary public source. [Dev versus Delta](https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87)

- **Devs** build Foundry and Gotham. Focus: one capability, many customers.
- **Deltas** (Forward Deployed Software Engineers) deploy those platforms. In 2019 they sat in Business Development. Focus: one customer, many capabilities. Success is impact on the customer’s goal.
- The post says “Delta” is “a throwback to our early days, when each team in Business Development was named after a letter in the NATO alphabet.”
- Elisa, a New York Delta: consultants “generally create a one-time analysis, recommendation, or solution to a specific problem,” while Palantir works with customers “to build a long-term solution that allows the customer to continuously improve themselves.” Dyon said Deltas deploy existing software products. Several Deltas described contributing missing features back to the platform, in coordination with product teams. The “reject the consultant label” line is a synthesis of those remarks, not one Palantir sentence.

The non-engineering counterpart is the **Deployment Strategist**, internally **Echo**. Echoes find the important problem, locate datasets, work with FDEs, train users, and present to executives. Many 2026 AI startups have no Echo equivalent, so their FDEs do both jobs.

Palantir’s 2020 day-in-the-life post profiles an FDSE configuring Gotham for a U.S. Defense customer: pipelines, access controls, workflow design, incident response. Embedding does not always mean physical co-location. [Day in the life](https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1)

The 2020 S-1 is the regulatory statement of the model: “Our forward deployed engineers (‘FDEs’) have travelled to bases in Afghanistan and factories in the industrial Midwest to deploy our platforms. Time in the field adds to the continuous improvement of our platforms.” It also says “Our FDEs are our first line in identifying research and development opportunities for our platforms.” The next sentence: “Instead of hard-wiring those observations into bespoke applications, our developers incorporate them into flexible platforms that adapt to the realities that our customers face.” [S-1](https://www.sec.gov/Archives/edgar/data/1321655/000119312520230013/d904406ds1.htm)

Palantir also uses “AI FDE” as a **product** name in Foundry documentation: an agent that operates Foundry through conversation. Distinguish the person from the agent.

## Disputed origin dates

The public record does not support a single founding date.

| Claim | Source | Status |
| --- | --- | --- |
| Sankar says Karp asked in 2006 why French restaurants are good; Sankar named the approach FDE in 2007 | [The Primacy of Winning](https://www.piratewires.com/p/primacy-of-winning-shyam-sankar-palantir), 8 April 2024 | First-person. No contemporary 2007 document found. |
| Sankar joined in 2006 as employee #13 and “envisaged” the FDE role | [Congressional biography, 16 Sep 2024](https://www.congress.gov/118/meeting/house/117651/witnesses/HHRG-118-AS00-Bio-SankarS-20240916.pdf), [shyamsankar.com](https://www.shyamsankar.com/about) | Official bio. Does not independently date the 2007 naming. |
| Science calls Sankar and Asher Sinensky “forward-deployed engineers” | John Bohannon, [Science, 24 July 2009](https://www.science.org/doi/10.1126/science.325_409) | Earliest widely cited contemporary published use. |
| HBGary email: Matthew Steckman signs “Forward Deployed Engineer” | [WikiLeaks, 21 Dec 2009](https://wikileaks.org/hbgary-emails/emailid/6946) | Contemporary primary signature. Direct page fetches have timed out; the signature was recovered from WikiLeaks indexed text. |
| GovCon 5 program lists multiple Palantir Forward Deployed Engineers, including Trae Stephens | [WikiLeaks file](https://www.wikileaks.org/hbgary-emails/fileid/14176/5009), 7 April 2010 | Contemporary primary. Earlier than the June 2010 HuffPost piece. |
| HuffPost, TechCrunch, and a WikiLeaks email use the title | [HuffPost, 10 June 2010](https://www.huffpost.com/entry/hot-party-cool-technologi_b_607043), [TechCrunch, 25 June 2010](https://techcrunch.com/2010/06/25/palantir-the-next-billion-dollar-company-raises-90-million/), [WikiLeaks HBGary](https://www.wikileaks.org/hbgary-emails/emailid/4175) | Title in ordinary use by mid-2010. HuffPost and TechCrunch still called Sankar VP or Director of Business Development. |
| i2 complaint names Sankar “Director of Forward Deployed Engineering” and alleges Sinensky was an FDE since 2005 | [i2 complaint](https://storage.courtlistener.com/recap/gov.uscourts.vaed.256673/gov.uscourts.vaed.256673.1.0.pdf), 9 August 2010 | Adverse-party allegation. |
| Palantir, Sankar, and Sinensky answers: Sinensky FDE since about mid-2007; Sankar currently Director of Forward Deployed Engineering; Sinensky was not an FDE in 2005 or 2006. Sankar joined in March 2006 as Director of Business Development | [Palantir answer](https://storage.courtlistener.com/recap/gov.uscourts.vaed.256673.72.0.pdf), [Sankar answer](https://storage.courtlistener.com/recap/gov.uscourts.vaed.256673/gov.uscourts.vaed.256673.73.0.pdf), [Sinensky answer](https://storage.courtlistener.com/recap/gov.uscourts.vaed.256673.74.0.pdf), 19 October 2010 | Strongest contemporary primary dating found. Does not prove a 2007 coinage. No contemporary document names a single first FDE. |
| Scianna later says Sankar was Palantir’s first FDE in 2006 | [What’s In A Name](https://embracingemergence.beehiiv.com/p/what-s-in-a-name-forward-deployed), 28 October 2024 | Later recollection. Conflicts with Sankar’s 2007 naming date and with the 2010 court answers. |
| Shafer later says the title and role started in late 2007 or early 2008 | [UATX talk](https://www.youtube.com/watch?v=fgaWlM2z8ng), 4 November 2025 | Later recollection. Closer to the court record than Scianna’s 2006 claim. |
| a16z dates the title recast to 2011 | Tom Hollands, [Forward-deployed Job Titles](https://a16z.com/forward-deployed-job-titles/), 27 January 2026 | Secondary. Conflicts with 2009–2010 public use. Useful as a theory of title arbitrage. |
| Kim and Hwang date Palantir FDE origin to 2006 | [SSRN 6374660](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6374660), 19 Mar 2026 | Preprint. Conflicts with the 2010 court answers that Sinensky was not an FDE in 2005 or 2006. |
| Dharmadhikari dates the Palantir label to the early 2010s | [GitHub PDF](https://github.com/advait27/AI-Research), Zenodo Sep 2026 | Preprint. Later than Science 2009 and the 2010 court answers. |
| Trae Stephens: “Titles were meaningless… I was called a forward deployed engineer, but my job function was to manage the sales pipeline.” | [Fortune, 2018](https://fortune.com/2018/06/06/trae-stephens-founders-fund/) | Complicates the “no salespeople” origin story. |
| Orosz: FDSE/Delta dates to the early 2010s; until about 2016 Palantir had more FDEs than core engineers | [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers) | Secondary synthesis. Not a filing. |

Teach the range. The French-restaurant story is now standard origin lore. Sankar’s 2024 essay is the dated first-person naming account. Karp retold a French-waiter version at AIPCon 11 on 10 September 2026 without the 2007 naming claim. [AIPCon 11 transcript](https://stockanalysis.com/stocks/pltr/transcripts/750256-aipcon-11/). Investors, Sankar writes, thought the services-like role would depress software margins. No 2006–2008 published use of the Palantir title was found. Absence is not proof the title did not exist internally.

The S-1 later disclosed that Palantir had begun hiring a direct sales force in late 2018, and that the sales force remained “about 3% of our total headcount.” The early “no sales team” claim and the later sales organization can both be true of different periods. [S-1](https://www.sec.gov/Archives/edgar/data/1321655/000119312520230013/d904406ds1.htm), [424B4](https://www.sec.gov/Archives/edgar/data/1321655/000119312520258493/d904406d424b4.htm)

## Title evolution, 2008–2013

Public recruiting language lagged the field title.

- 18 June 2008: a recruiting note described Palantir hiring “software engineers, business developers, and QA.” No FDE title. [chenjen.blogspot.com](http://chenjen.blogspot.com/2008/06/palantir-seeks-new-hires.html)
- 7 April 2010: the GovCon 5 program lists multiple Forward Deployed Engineers, including Trae Stephens, Alex Fishman, and Geoffrey Stowe, and separately lists Bob McGrew as Director of Engineering. FDE was already distinct from core engineering. The same program still calls the product “Palantir Government 2.4.” [DocsLib copy](https://docslib.org/doc/4192552/govcon5-program-guide-pdf-665-13-kib-application-pdf)
- 19 October 2010: Palantir’s i2 answer says Forward Deployed Engineers often need to run i2’s software, “which they have done in the field at the request of troops on the ground.” Contemporary description of field work. [Palantir answer](https://storage.courtlistener.com/recap/gov.uscourts.vaed.256673.72.0.pdf)
- 27 June 2011: Dave Kellogg’s first sustained outsider critique: field staff look like pre-sales and consulting; calling them engineers may move cost from COGS to R&D. [Kellblog](https://www.kellblog.com/why-palantir-makes-my-head-hurt/)
- 22 November 2011: Bloomberg: “Instead of traditional salespeople, Palantir has what it calls forward deployed engineers.” Sankar is director of those engineers. [Bloomberg archive](https://web.archive.org/web/20200922010507/https://www.bloomberg.com/news/articles/2011-11-22/palantir-the-war-on-terrors-secret-weapon)
- 23 September 2012: Palantir culture page profiles Melody, Trae, and Priya as Forward Deployed Engineers. Recruiter Amanda: “If you ask 10 different Forward Deployed Engineers what they do, you’ll get 10 different answers.” The same page: “We don’t build one-off solutions.” [Wayback](https://web.archive.org/web/20120923202936/www.palantir.com/engineering-culture)
- 31 July 2012: WIRED describes Palantir “embedded analysts,” mostly former military and intelligence users. [WIRED](https://www.wired.com/story/joining-the-dots/)
- August 2013: a preserved Deployment Strategist ad says those seats “work side by side with our Forward Deployed Engineers,” with 25–75% travel. Aggregator date; treat cautiously. [NAOMBAKAZI copy](http://naombakazi.blogspot.com/2013/08/deployment-strategist.html)
- 7 June 2013: an HN snapshot of Palantir openings lists Embedded Analyst, Forward Deployed Engineer, and Forward Deployed Software Engineer at the same time. FDSE was not a clean 2011 rename of FDE. [HN](https://news.ycombinator.com/item?id=5839392)
- 14 August 2013: Forbes: “forward-deployed engineers” crawl, tag, and integrate customer data. Forbes also dates JPMorgan’s start to 2010 via NYPD. Later journalism has given other JPMorgan dates and an unverified “as many as 120” FDE figure. [Forbes](https://www.forbes.com/sites/andygreenberg/2013/08/14/agent-of-intelligence-how-a-deviant-philosopher-built-palantir-a-cia-funded-data-mining-juggernaut/)

The 2019 Dev versus Delta post is the earliest Palantir-authored public explanation of Delta found here. It does not date when NATO-letter teams began. This pass did not find a 2010–2013 Palantir page that says “Echo.” Treat Echo as later internal naming unless an earlier primary source turns up.

## Gotham, Foundry, and later filings

The 2020 prospectus says Palantir released Gotham in 2008 for intelligence customers, and Foundry in 2016. The same filing says Credit Suisse “began using Foundry in 2013.” Prefer the S-1 for Palantir’s own dating, and note that Foundry use and Foundry release are different events.

The FY2020 Form 10-K still used the S-1 sentence: “Our forward deployed engineers (‘FDEs’) have travelled to bases in Afghanistan and factories in the industrial Midwest to deploy our platforms.” [FY2020 10-K](https://www.sec.gov/Archives/edgar/data/1321655/000119312521060650/d65934d10k.htm) The FY2021 10-K drops that sentence. Its remaining FDE hit is the hyphenated risk-factor phrase “forward-deployed engineers.” [FY2021 10-K](https://www.sec.gov/Archives/edgar/data/1321655/000119312522050913/d273589d10k.htm)

FY2025 10-K language searched in this pass does not use “forward deployed” or FDE. The EDGAR HTML, reopened 30 December 2026, says “We embed directly with customers” and “we embed with our users.” That is a disclosure shift. Palantir’s public careers pages still use Forward Deployed Software Engineer. 2026 earnings calls still use FDE for the human role and AI FDE for a Foundry agent. Filing and transcript inventory: [27-sec-filings-and-earnings-transcripts.md](27-sec-filings-and-earnings-transcripts.md). [FY2025 10-K PDF](https://investors.palantir.com/files/2025+FY+PLTR+10-K.pdf), [FY2025 10-K EDGAR](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000011/pltr-20251231.htm)

The secondary claim that Palantir had more FDEs than product engineers until about 2016 was not found in S-1 or 10-K headcount tables in this pass.

## How Foundry emerged from field work

Nabeel Qureshi, FDE from 2015 to 2023, is the best long practitioner account. [Reflections on Palantir](https://nabeelqu.co/reflections-on-palantir)

- FDEs typically worked onsite 3–4 days a week.
- They learned manufacturing, healthcare, intelligence, and aerospace processes, then built software against those processes.
- Product engineers productized the cruft: Magritte for ingestion, Contour for visualization, Workshop for quick web apps.
- He cites Foundry later driving more than half of company revenue, and 80% gross margins in 2023 versus Accenture at 32%. Those margin figures are his account of a services-to-product pivot, not a substitute for the filings.
- His first engagement was Airbus in Toulouse, living there for a year. He describes the software as “Asana, but for building planes,” and says it helped 4× the manufacturing pace. That outcome is his account.
- Data integration was the real work. Politics around data ownership could consume an entire 8–12 week pilot.
- New hires were sent *Impro*, *The Looming Tower*, *Interviewing Users*, *Getting Things Done*, and an early draft of *Principles*.

Bob McGrew’s gravel-road metaphor is the same loop in startup language: the FDE builds a scrappy path for one customer; product engineering paves it for the next customers. He also says a company that can already scale a standard product should not adopt the FDE strategy. [YC](https://www.youtube.com/watch?v=Zyw-YA0k3xo)

## Historical ancestors

The work is older than the title. No pre-Palantir employer using the exact title “Forward Deployed Engineer” was found in this pass.

IBM had two field roles that later writing often collapses. Customer engineers installed and repaired hardware on site. IBM’s current z/OS skills page still uses that name. IEEE Annals documents IBM customer-engineering maintenance manuals from the 1930s to the 1980s. The Annals TOC lists Cortada, “A Hidden IT ‘Best Seller’,” vol. 46, no. 1, pp. 48–58. The abstract says those manuals were available only to IBM customer engineers. The full article was not opened. [IBM z/OS Basic Skills](https://www.ibm.com/docs/en/zos-basic-skills?topic=world-what-roles-do-vendors-play), [IEEE TOC](https://www.computer.org/csdl/magazine/an/2024/01), [DOI](https://doi.org/10.1109/MAHC.2023.3345654) Systems engineering as a career was created on 5 December 1960. Early work was installation assistance, including wiring accounting-machine boards; later it became application programming, systems programming, and account coverage. By 1985 the force exceeded 20,000 worldwide. In 1969, systems-engineering services became a chargeable option. [IBM Systems Journal, 1985](https://www.mirrorservice.org/sites/www.bitsavers.org/pdf/ibm/IBM_Systems_Journal/243/ibmsj2403a4C.pdf), [IBM customer letter, 23 June 1969](https://archive.computerhistory.org/resources/access/text/2014/06/102712825/102712825-05-01-acc.pdf)

The strongest pre-Palantir productization cases are CICS and HASP/JES2. IBM’s 1985 history says both evolved from branch-office systems-engineering efforts. [Same 1985 paper](https://www.mirrorservice.org/sites/www.bitsavers.org/pdf/ibm/IBM_Systems_Journal/243/ibmsj2403a4C.pdf) IBM Redbook SG24-7952 names Ben Riggins as assigned to Virginia Light and Power, dates Public Utility CICS to April 1968, and dates the CICS product release to 8 July 1969. [SG24-7952](https://www.redbooks.ibm.com/redbooks/pdfs/sg247952.pdf) Burt Grad’s 2007 oral history says CICS work was done with Commonwealth Edison in Chicago, and that Type III programs came from field systems engineers with no guarantee of support. [CHM oral history](http://archive.computerhistory.org/resources/text/Oral_History/Grad_Burt/102701925.05.01.acc.pdf) Wikipedia’s Michigan Bell account cites an IBM archives page. The live IBM URL now 404s. A 6 December 2022 Wayback snapshot of that page, metadata dated 23 January 2003, says: “IBM's Customer Information Control System (CICS), first developed in conjunction with Michigan Bell in 1966, is introduced.” That documents the Michigan Bell wording Wikipedia cites. It does not settle the first-customer dispute with Virginia Light and Power or Commonwealth Edison. [IBM archives Wayback, 6 Dec 2022](https://web.archive.org/web/20221206213456id_/https://www.ibm.com/ibm/history/history/year_1968.html) Teach the field origin. Do not teach a single first customer.

RFC 468 says HASP was originally written by a local IBM group for NASA Houston. SHARE historian Jack Schudel writes that IBM SEs in Houston developed HASP and that it later became JES2. [RFC 468](https://rfcinfo.com/rfc-468/3-appendix-a-hasp-multileaving/), [SHARE](https://blog.share.org/Article/zossygirl-history-of-jes2)

Semiconductor field application engineers are the hardware analogue most often cited in 2025–2026 FDE discussion. AMD’s 2009 oral history records a first FAE manager, a six-person start, and customers who “gave us ideas for new products.” [AMD 2900 oral history](https://archive.computerhistory.org/resources/text/Oral_History/AMD_2900/102658341.05.01.pdf) EE Times, 23 November 1999, records Intel requiring distributors to hire FAEs in the late 1970s. [EE Times](https://www.eetimes.com/the-inside-story-about-demand-creation-and-design-registration/) FAE success is usually a design win on an existing part. Palantir’s claimed loop is discovery of what an unfinished platform should become.

NVIDIA’s Jensen Huang said on 4 March 2026: “Apparently there's this new idea called forward deployed engineers or something like that. NVIDIA's had DevTech engineers 33 years ago.” That is Huang’s recollection of a practice, not a 1993 job posting recovered here. [Morgan Stanley TMT transcript](https://stockanalysis.com/stocks/nvda/transcripts/577830-morgan-stanley-technology-media-telecom-conference-2026/)

SAP MaxAttention, dated to 2003 by SAP Japan, and Oracle Advanced Customer Support embed specialists around a mature estate. Microsoft’s 18 February 1997 announcement expanded on-site Enterprise Program Management and Premier Support. [SAP Japan](https://news.sap.com/japan/2023/07/sap-maxattention-movie/), [Microsoft, 1997](https://news.microsoft.com/source/1997/02/18/microsoft-enhances-enterprise-services-with-expanded-on-site-offerings-and-support-by-service-partners/) Japanese 客先常駐 and Indian onsite “body shopping” share customer-site presence. They usually lack a vendor productization loop. Detail is in [15-adjacent-roles-gtm-and-economics.md](15-adjacent-roles-gtm-and-economics.md) and [17-international-and-non-us-perspectives.md](17-international-and-non-us-perspectives.md).

The distinctive Palantir claim is not embedding. It is using embedding to discover what the product should become, then compounding that discovery into a platform.

## Title variants

| Title | Typical 2026 meaning |
| --- | --- |
| Forward Deployed Engineer (FDE) | Industry shorthand |
| Forward Deployed Software Engineer (FDSE) | Palantir’s formal engineering title; also used by Scale and some OpenAI posts |
| Delta / Echo | Palantir internal names |
| Forward Deployed AI Engineer / AI FDE | LLM workflow deployment; also a Palantir product name |
| Applied AI Engineer | Often overlapping; Anthropic places FDEs near Applied AI |
| Agent Engineer | Sierra’s customer-facing agent title |
| Frontier Deployed Engineer | Anthropic Academy’s training title |
| 前线部署工程师 / 前沿部署工程师 | Chinese-language titles used by ByteDance, Alibaba Cloud, Tencent, MiniMax, Siemens China |
| Internal FDE | Enterprise employees doing embedding inside their own company |
| Frontier engineer | Infosys’s name for its planned FDE bench |

## What “forward deployed” does not automatically mean

- Physical presence is common, not universal. Many posts say 20–50% travel. Defense field roles can reach 75–80%.
- The engineer is not necessarily quota-carrying.
- The role is not automatically more prestigious than product engineering. WSJ’s March 2026 piece is titled “The Hottest Job in Tech Isn’t Very Glamorous.”
- A Chinese or Indian posting titled FDE may be onsite delivery, night-shift support, or genuine product embedding. Read the duties.

Adjacent-role economics are in [15-adjacent-roles-gtm-and-economics.md](15-adjacent-roles-gtm-and-economics.md). Defense etymology and contractor status are in [11-defense-government-and-dual-use.md](11-defense-government-and-dual-use.md).
