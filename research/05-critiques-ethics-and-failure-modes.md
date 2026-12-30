# Critiques, ethics, and failure modes

A heroic account of FDE produces people who cannot recognize a bad engagement. The useful debate is whether embedding compounds into product, leaves the buyer able to run the system, and stays inside ethical customer selection.

## 1. Title inflation and FDE-washing

a16z’s Tom Hollands argues Palantir used **title arbitrage**: renaming undervalued integration work so high-agency engineers would take it. He distinguishes that from empty renaming: “If you’re just renaming ‘marketing coordinator’ to ‘growth strategist,’ but keeping all the responsibilities the same, then you’re not doing title arbitrage: you’re doing title inflation.” His 2011 dating of the recast conflicts with 2009–2010 public title use. The analytical claim still stands: the title raised the status of field work. [Forward-deployed Job Titles](https://a16z.com/forward-deployed-job-titles/)

Gartner, 29 September 2026: many providers now use “forward deployed” for implementation, professional services, solution engineering, or AI consulting. Some charge premium fees without delivery depth, program management, or change-management maturity. Through 2028, **less than 20%** of FDE engagements will turn recurring customer needs into vendor core-product capabilities. That figure is a **prediction**, not a measured share. [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-09-29-gartner-predicts-70-percent-of-enterprises-will-abandon-agentic-ai-built-by-vendor-forward-deployed-engineering-by-2028)

Sankar’s test is stricter than Gartner’s label critique: if field pain cannot be metabolized into product, the work is sparkling sales engineering. On the Q2 2026 earnings call he said: “Remember, only Palantir has FDEs. Everyone else has sparkling sales engineers.” That is company rhetoric, not an audited comparison. [Stratechery excerpt](https://www.machinebrief.com/news/an-interview-with-palantir-cto-shyam-sankar-about-the-ai-rel-l824), [Motley Fool transcript](https://www.fool.com/earnings/call-transcripts/2026/08/10/palantir-pltr-q2-2026-earnings-call-transcript/)

Hacker News treated the title as branding as early as 2014 and 2016. In June 2026, commenters described a wave of “fde-washing”: companies adopting the role, or renaming existing roles, without the product loop that made Palantir’s version work. [HN 2014](https://news.ycombinator.com/item?id=8332583), [HN 2016](https://news.ycombinator.com/item?id=11647671), [HN 2026](https://news.ycombinator.com/item?id=48373691)

Orosz’s later practitioner note: “In practice, most FDEs do not seem to contribute back to platforms.” That is observation, not a census. [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers)

## 2. Consulting in a better logo

Critics argue the daily work is the old SI job: integrate systems, sit with stakeholders, file bugs upstream. The strongest reply is not “this is not consulting.” It is three conditions: the vendor employs the implementer; the work is supposed to change the product; the customer should be left able to operate the system. If those fail, the critique holds.

McKinsey’s October 2026 explainer is itself evidence of convergence: FDE and consultant roles are merging, and leaving behind a working product is the distinction that still matters. The live McKinsey page returned 403 to automated fetch in this pass; the URL is retained. [McKinsey](https://www.mckinsey.com/featured-insights/mckinsey-explainers/what-is-a-forward-deployed-engineer)

Forrester’s Ashutosh Sharma, 30 July 2026: Deloitte naming an FDE practice in December 2025 “read as a consulting rebrand with better vocabulary.” He calls FDEs “training wheels” that work only if someone eventually takes them off. [Forrester](https://www.forrester.com/blogs/forward-deployed-engineers-are-the-training-wheels-for-ai-reinvention/)

SI adoption of the title is observed. Accenture launched a Microsoft FDE practice on 18 March 2026. Salesforce’s FDE Partner Network, 15 April 2026, includes Accenture, Deloitte, PwC, IBM Consulting, and others. Whether SI FDEs keep a product loop is unmeasured at industry scale. [Accenture](https://newsroom.accenture.com/news/2026/accenture-launches-microsoft-forward-deployed-engineering-practice-to-help-organizations-scale-ai-across-the-enterprise), [Salesforce](https://www.salesforce.com/news/stories/salesforce-launches-forward-deployed-engineer-partner-network-announcement/)

OpenAI’s own FDE page still draws the line: “Do FDEs provide professional services? No. FDEs are customer-facing engineers who work alongside professional service partners.” AWS: unlike traditional consulting, AWS FDE “builds for the long term.” Those are employer claims. Test them against org placement and whether field work changes the product. [OpenAI FDE](https://openai.com/business/forward-deployed-engineering/), [AWS](https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers)

Indian IT executives have said FDE is another value-added service, not a new business model. That is a useful local critique of services-scale adoption. [AIM](https://analyticsindiamag.com/it-services/inside-indian-its-scramble-to-build-an-army-of-forward-deployed-engineers)

## 3. Buyer-side dependency

Gartner predicts that by 2028, **70%** of enterprises will abandon agentic AI built by vendor FDE, trapped by cost and unable to evolve the systems themselves. The 70% figure is about abandoning vendor-built agentic systems, not abandoning the FDE practice itself. The remedy is contractual and operational: use FDE only for problems that need deep product expertise; name an executive sponsor accountable for outcomes; specify IP, knowledge transfer, and exit; embed FDEs with internal experts; execute the exit plan.

These are forecasts. They match a real structural risk: a system that only the vendor can change. No public audit was found showing what share of 2026 FDE engagements actually exited.

Manhattan Associates CEO Eric Clark, quoted by Constellation: after a 90-day FDE proof of concept, “we've got customers that say there's no way we can turn this off.” Larry Dignan: look for FDE pricing, and remember FDEs “may be part of a broader vendor dependency play.” He also predicts FDEs “won’t be needed in a few years.” That is a forecast. [Constellation](https://www.constellationr.com/insights/news/forward-deployed-engineers-promise-peril-ai-deployments)

David Gallacher, California Management Review, 14 September 2026: “Those FDEs really work for the vendor, not the client, and their objectives are not automatically aligned.” Buyer test: can the internal team independently extend the system six months after handoff, without a change order. [CMR](https://cmr.berkeley.edu/2026/09/ai-reinvention-series-build-buy-or-rent/)

AWS writes the opposite design: customers move from observers to co-builders to autonomous operators, with knowledge graphs and runbooks left in the customer’s account. OpenAI’s Colin Jarvis: “If we make ourselves obsolete every couple of months, our FDE team is doing its job.” Both are vendor design intent.

Buyer-side practice is in [19-buyer-side-contracts-security-and-internal-fde.md](19-buyer-side-contracts-security-and-internal-fde.md).

## 4. Economics

One pole: trade early gross margin for a moat. a16z’s Joe Schmidt. [Trading Margin for Moat](https://a16z.com/services-led-growth/)

The failure mode is a services business with software-company costs. Ramp’s Leo Mehr calls the bad end state an octopus: a core product with a tentacle for each customer. Marc Andrusko, a16z, 16 January 2026: most copycats risk becoming “Accenture for X with a nicer front-end.” [Palantirization](https://a16z.com/the-palantirization-of-everything/)

F-Prime’s Rocio Wu, 6 February 2026: “If every deal requires bespoke engineering, you don’t have a product; you have a consultancy with a logo.” Her rule of thumb: if more than 30–40% of deployments require significant FDE effort, the problem is product design. That is a practitioner heuristic, not a measured industry threshold. She prefers milestone-based, time-bound embedding, usually three to six months. [F-Prime](https://www.fprimecapital.com/blog/the-uncomfortable-truth-about-fdes/)

Qureshi’s Palantir account is the success case of the same bet: years of expensive field work, then Foundry and software margins. Copying the field motion without a productization path copies the cost without the payoff.

ICONIQ’s unresolved question is attribution: companies often cannot say how much of a deal the FDE drove, which is why pricing remains fragmented. [ICONIQ](https://www.iconiq.com/growth/reports/the-fde-advantage-turning-deployment-into-compounding-value)

Palantir’s 2020 prospectus is the filing-level version of the bet. Contribution margin was 21% in 2019 and 55% in Q2 2020. In 2019, Acquire-phase customers produced $0.6 million of revenue and a $65.4 million contribution loss. Expand-phase customers produced $176.3 million at (43)% contribution margin. Scale-phase customers produced $565.7 million at 55%; the top 25% of Scale customers ran at 87%. Palantir also said it may keep allocating FDEs to an account “even if those allocations reduce contribution margin in the short term.” [424B4](https://www.sec.gov/Archives/edgar/data/1321655/000119312520258493/d904406d424b4.htm)

Later filings show software-like **company** margins:

- FY2025 10-K: gross margin 82% (84% excluding stock-based compensation); contribution margin 66%. Cost of revenue includes “field-service representatives.” A text search of the FY2025 10-K extract in this pass did not find “FDE” or “forward deployed.” [FY2025 10-K](https://investors.palantir.com/files/2025+FY+PLTR+10-K.pdf)
- Q1 2026 10-Q: GAAP gross margin 87%; contribution margin 73%. [Q1 2026 10-Q](https://investors.palantir.com/files/2026%20Q1%20PLTR%2010-Q.pdf)
- Q2 2026 call: adjusted gross margin 86%. [transcript](https://www.fool.com/earnings/call-transcripts/2026/08/10/palantir-pltr-q2-2026-earnings-call-transcript/)

No filing breaks out FDE-attributable margin. Reading 86–87% gross margin as “FDEs run at software margins” is the wrong inference. Later Palantir margins show the model **can** reach software economics after a platform exists. They do not show that a 2026 startup FDE team will.

Palantir’s prospectus also warns that customers often expect labor contracts in which custom software IP is owned by the customer. Palantir sells platforms “on a productized basis.” Buyer implication: a productized FDE vendor may retain field-built IP unless the contract says otherwise.

## 5. Labor conditions

Travel of 20–50% is standard. Anduril field roles can reach 80%. Palantir Echo roles can reach 75%. Qureshi described a culture of “get on a plane first, ask questions later.” Barry McCardel told the WSJ the work is planes, ordinary hotels, and windowless conference rooms, and that customers often do not use what was built. The WSJ full text remains paywalled; use the reporter’s recap as reported speech. In his own essay he wrote that a true FDE culture has to accept burnt-out husks of FDEs, and that individual deployments can have terrible margins because the work is R&D, not COGS. [McCardel](https://www.barry.ooo/posts/fde-culture), [WSJ](https://www.wsj.com/cio-journal/the-hottest-job-in-tech-isnt-very-glamorous-dc29ab3e)

FDE Council’s 90-day posting sample, 6 September–5 December 2026: 65% of consultant/vendor FDE postings with full text mention travel, usually 25–50% or more; 0 of 7 in-house postings with full text mention travel. That is a posting snapshot, not hours worked. The authors say do not read 434 consultant postings to 15 in-house postings as a market ratio; the in-house count is a floor. [FDE Council](https://www.fdecouncil.com/research/in-house-vs-consultant-fde/)

Les Echos quoted a Paris FDE on industrial-zone hotels and night coding. Computer Sweden compared FDEs to time-and-motion men who need the keys to the firm. Computerwoche warned of vendor lock-in and operational knowledge leaving with the FDE team. 数据猿 argued that Chinese FDE work splits into productized field engineering and onsite delivery under a new name. No union was found that has organised specifically around FDEs.

Women were 18% of U.S. forward-deployed hires in LinkedIn’s 2025 data. Travel and onsite norms fall unevenly.

## 6. Prestige

Software culture still treats product engineering as “real” engineering and customer work as support. Palantir’s title strategy tried to reverse that ranking. Prestige rose in 2026 hiring markets. The work did not become easy.

## 7. Ethics and contested customers

Palantir’s history is inseparable from intelligence, defense, policing, and immigration enforcement. Qureshi’s essay is unusually direct about morally grey customers and protests outside Palantir offices. He describes Palantir disengaging from ICE Enforcement and Removal Operations while continuing with Homeland Security Investigations. That is his account.

In 2018 Google employees asked the company to cancel Project Maven. In 2025 former Palantir employees published a letter saying founding principles had been violated. WIRED reported that ICE was paying Palantir $30 million for ImmigrationOS. [Guardian](https://www.theguardian.com/commentisfree/2018/apr/04/google-ceo-drones-ai-war-surveillance), [NPR](https://www.npr.org/2025/05/05/nx-s1-5387514/palantir-workers-letter-trump), [WIRED](https://www.wired.com/story/ice-palantir-immigrationos/)

EFF, 20 April 2026: Palantir describes ELITE as prioritized enforcement. EFF cites Oregon testimony that ICE used ELITE for sweep locations, including Medicaid data, and a leaked guide telling operators to disable filters. EFF’s conclusion, measured against Palantir’s own human-rights policy, is that continuing ICE work is “indefensible.” Claims about how ICE actually used ELITE rest on testimony, leaks, and advocacy, which Palantir has contested in part. [EFF](https://www.eff.org/deeplinks/2026/04/palantir-has-human-rights-policy-its-ice-work-tells-different-story)

WIRED, 21 May 2026: a Palantir hack week built ICE-related audit tools. A team lead wrote that “commercial FDEs across the company wanted to jump into the breach.” WIRED also reported a February DHS purchasing agreement and an $86 million ImmigrationOS extension covering the pilot through spring 2027. [WIRED hack week](https://www.wired.com/story/palantir-held-a-hack-week-to-add-new-controls-to-software-used-by-ice/)

Palantir’s Human Rights Policy says working to protect fundamental human rights “requires engagement, including engagement with the institutions whose vital tasks exist in tension with certain human rights.” It also says policy commitments “do not extend to our customers given our limited role.” [Human Rights Policy PDF](https://www.palantir.com/assets/xrfr7uokpv1b/29IHCTisO8v2pofVMrxtnX/7e91f4f393074f69ae047d01eaebabce/Palantir_Human_Rights_Policy.pdf)

Embedding makes the engineer a co-author of operational workflows. Customer selection, data rights, and the difference between vendor responsibility and government use are professional questions. Defense detail is in [11-defense-government-and-dual-use.md](11-defense-government-and-dual-use.md).

Microsoft’s Frontier announcement says customer IP must not be used to commoditize the customer. That is an employer claim. Test it in architecture and contracts.

## 8. The MIT “95%” statistic

MIT NANDA’s July 2025 report, *The GenAI Divide: State of AI in Business 2025*, is widely cited for the claim that 95% of enterprise GenAI pilots fail. The report labels itself “Preliminary Findings.” Methods: “over 300 publicly disclosed AI initiatives, structured interviews with representatives from 52 organizations, and survey responses from 153 senior leaders.” The executive summary says “95% of organizations are getting zero return.” The funnel for task-specific tools: 60% investigated, 20% piloted, 5% “successfully implemented.” Authors: figures are “directionally accurate based on individual interviews rather than official company reporting.” Success meant marked and sustained productivity and/or P&L impact. [Report PDF copy](https://assets-eu-01.kc-usercontent.com/7ff82934-dc53-0199-2df4-63cc0bc840bc/1c9155fa-b0bf-4d3b-b3d6-edaf626f3f78/v0.1_State_of_AI_in_Business_2025_Report.pdf)

Fortune, 18 August 2025, popularized “95% of generative AI pilots at companies are failing” and reported 150 interviews and 350 employees. Those sample sizes do not match the published PDF’s 52 / 153. [Fortune](https://fortune.com/2025/08/18/mit-report-95-percent-generative-ai-pilots-at-companies-failing-cfo/)

A later claim-check notes that the 5% figure is a share of organizations reaching production, not a measured pilot-failure rate. Ray Poynter / NewMR, 31 May 2026: if 20% pilot and 5% succeed, roughly one quarter of the organisations that actually ran a pilot cleared a deliberately demanding bar. The same PDF reports generic LLM chatbots with a pilot-to-implementation rate around 83%. Teach the deployment gap. Do not teach “95% of pilots fail” as settled fact. [claim check](https://www.ai-first.company/evidence/claim-checks/mit-95-percent-of-ai-pilots-fail/), [NewMR](https://newmr.org/blog/myth-number-2-mit-showed-that-95-of-ai-pilots-fail/)

## 9. Longevity

Christian & Timbers told TechCrunch the role might fade if agents automate deployment. OpenAI’s Jarvis says success means making FDEs unnecessary for a class of problem. ICONIQ argues the title may fragment while the underlying job — helping large organizations change how they work — remains.

The durable residue is likely to be problem definition, trust, data access, and organizational change. Those are the parts coding agents do not automatically absorb.

## 10. Academic framing

Elizabeth H. Eley, *Academy of Management Review*, 15 September 2026, theorizes unconventional job titles as strategic signals. Crossref confirms the paper. The retrieved abstract discusses “chief storyteller” and “happiness hero,” not FDE. The reference list cites a Reuters FDE labor story. Full text was not opened. Use it as a seminar prompt: separate the work from the branding. doi:10.5465/amr.2024.0311

## Reading rule

The genuine FDE test is the product loop plus exit. Palantir is the existence proof and the exception. The loudest numbers are the weakest evidence: Gartner 70% and <20% are predictions; MIT 95% is a preliminary, misquoted estimate; Palantir’s 86–87% gross margin is real and is not an FDE margin.
