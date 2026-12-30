# Buyer side, contracts, security, and internal FDE

Most FDE writing is vendor-side. Buyers experience a different problem: a working system they cannot change after the vendor leaves.

The FDE title now covers three buyer situations that should not be mixed:

1. **Vendor or lab FDE.** Palantir, OpenAI, Anthropic, AWS, Microsoft Frontier Company, Google Cloud. Engineers sit inside the customer and are supposed to feed the vendor product.
2. **Partner-delivered FDE.** Accenture, Deloitte, DXC, Cognizant, and similar SIs. Scale is the pitch. Gartner and Forrester warn the work can revert to consulting.
3. **Internal FDE.** The buyer’s own employee, embedding with internal business or engineering teams. This is the 2026 shift documented by WSJ, Forrester, and live job posts.

## Gartner’s three-phase buyer model

Gartner, 29 September 2026, is the clearest public buyer checklist. [Press release](https://www.gartner.com/en/newsroom/press-releases/2026-09-29-gartner-predicts-70-percent-of-enterprises-will-abandon-agentic-ai-built-by-vendor-forward-deployed-engineering-by-2028)

**Before signing.** Use FDE only for problems that need deep product expertise, rapid adaptation, or close integration. Name an executive sponsor accountable for business outcomes, not only the implementation budget. Contract deliverables, knowledge transfer, IP rights, and exit.

**During delivery.** Embed FDEs with internal domain experts, engineers, and end users. Validate business results and the operating model, including autonomy versus human oversight, exception handling, and governance.

**Exit.** Execute the exit plan. Success is the enterprise’s ability to manage, optimize, and scale the system.

Gartner’s forecast — 70% abandonment by 2028 — is a warning about dependency, not a measured failure rate. Mukul Saha: “FDE success starts with getting the engagement structure right, from scope and incentives to governance, ownership, and exit.” Gartner also says many providers now use “forward deployed” as a label for implementation, professional services, solution engineering, or AI consulting.

Forrester, 19 November 2026: “the titles don’t always tell buyers what expertise they’re getting.” Buyers should establish who owns business rules, prompts, evaluation criteria, and integrations; whether those assets can be reused outside the platform; define success in business terms; assign an internal owner; and make knowledge transfer part of the vendor’s responsibilities. [Forrester](https://www.forrester.com/blogs/fdes-are-everywhere-what-b2b-leaders-should-expect/)

Gartner’s 20 August 2026 playbook summary, Saha and Nabeeha Ahmed: use vendor FDE “as a force multiplier, not a substitute for internal capability.” Full text is paywalled. A 22 October 2026 sourcing note, Alan Stanley, says FDEs “come with AI tools and combine full-stack coding with business consulting, commanding a significant rate premium.” Public summaries only. [Playbook](https://www.gartner.com/en/documents/8287721), [Sourcing note](https://www.gartner.com/en/documents/8541209)

## What AWS and Microsoft say buyers should keep

AWS: customers should leave with deployed systems, knowledge graphs, runbooks, architecture documentation, and trained internal champions. The semantic layer is deployed into the customer’s own AWS account. Customer data stays inside the customer’s governance framework. [AWS](https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers)

Microsoft: customer IQ — proprietary data, expertise, workflows, decision processes — must not be used to train models in ways that commoditize the customer. [Microsoft](https://blogs.microsoft.com/blog/2026/07/02/microsoft-frontier-company-ai-engineering-that-amplifies-and-protects-your-intelligence/)

These are vendor commitments. Buyers still need them in contracts.

## Contract questions a buyer should be able to answer

Public sources do not publish a standard FDE contract. The questions below are synthesized from Gartner, AWS, Microsoft, and practitioner accounts.

- Who owns field-built code, prompts, eval sets, connectors, and runbooks?
- What knowledge transfer is a deliverable, not a courtesy?
- What is the exit date, and what happens if internal teams are not ready?
- Can the customer modify the system without the vendor?
- Where does customer data reside, and who can access it?
- Are vendor engineers on customer laptops, jump hosts, or vendor machines?
- What audit logs exist for vendor access?
- Is the engagement priced as subscription, professional services, or outcome? ICONIQ found all three. [ICONIQ](https://www.iconiq.com/growth/reports/the-fde-advantage-turning-deployment-into-compounding-value)
- Who is the internal owner after week one, not only the executive sponsor?
- Can the internal team independently extend the system six months after handoff, without a change order? Gallacher treats that as the capability test. [CMR](https://cmr.berkeley.edu/2026/09/ai-reinvention-series-build-buy-or-rent/)

Palantir’s 2020 prospectus is the vendor-side IP warning. Palantir sells platforms “on a productized basis.” It notes that many customers expect labor contracts in which custom software IP is often owned by the customer. A productized FDE vendor may retain field-built IP unless the contract says otherwise. [424B4](https://www.sec.gov/Archives/edgar/data/1321655/000119312520258493/d904406d424b4.htm)

NHS England’s FDP contract explainer is a public buyer-side lock-in design: incremental terms, data export, NHS-owned IP in commissioned products including the Canonical Data Model, and Foundry IP remaining with Palantir. Palantir cannot commercialise NHS data or use it to train an AI model. Contractual claim. On 16 November 2026 the contract was extended to March 2029. The NAO later put expected five-year cost at £570 million against an original £163 million estimate. [NHS England](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/security-privacy/contract-explainer/), [NAO](https://www.nao.org.uk/press-releases/nhs-makes-progress-on-integrating-digital-patient-records-but-barriers-remain/)

Computerworld, 11 June 2026, and The Register, 22 October 2026, collect buyer warnings on stickiness, process-knowledge leaving with the FDE team, and licensing blindness. Those are practitioner and analyst claims. No public audit of FDE-mediated IP leakage between commercial customers was found. [Computerworld](https://www.computerworld.com/article/4180088/ai-vendor-fdes-key-considerations-and-concerns.html), [The Register](https://www.theregister.com/ai-and-ml/2026/10/22/vendors-asking-forward-deployed-engineers-to-make-good-on-trillion-dollar-ai-bet/5304366)

AWS FDE Terms are a rare public contract text. The customer owns Developed Content created specifically for that customer, including software and AI/ML assets such as trained or fine-tuned models, model weights, adapters, agents, prompts, orchestration logic, and datasets. AWS keeps Background IP, including reusable Delivery Tools: skills, agent definitions, prompts, templates, check definitions, scripts, and configurations. After the sprint, Developed Content remains in the customer environment and may be run without AWS Delivery Tools. Before access, the parties must approve a Security Plan covering least privilege, logging, monitoring, encryption, alerting, and onboarding/offboarding. PHI requires written Security Plan approval and an FDE BAA. The customer must provide equipment as reasonably necessary. The Terms do not say whose laptop is used. AWS describes the service as consultancy and professional services, not a staffing business. Contract text. [AWS FDE Terms](https://aws.amazon.com/legal/fde_terms/)

Infor FDE Engagement Terms, July 2026, take the opposite IP position. Infor owns use cases, work product, deliverables, configurations, integrations, models, code, workflows, tools, automations, and agents developed in the engagement. The customer assigns rights and receives a license that ends when the Order Form ends. Delivery is remote by default. Infor does not warrant that deployed AI use cases will achieve any particular business outcome. Contract text. [Infor FDE Terms](https://dam.infor.com/api/public/content/b5c5c4d63ebe413e8b74ff649414edfa?v=de9ed090)

Public practitioner advice converges on the same clauses: name an internal owner before signing; put capability transfer in the SOW as its own deliverable with its own acceptance test; date the exit. Public vendor MSAs that implement those clauses were not found in this pass.

## Security and operational constraints

Embedding is a security event. Public job posts and practitioner essays recur on the same constraints:

- Least privilege, customer identity, and secrets handling
- VPC, private link, or on-prem deployment
- Airgap, DDIL, and no admin rights on government machines
- Healthcare PHI, finance PCI, GDPR/DPDP, data residency
- Semiconductor and defense customers who will not put factory or mission data on a public cloud. Constantin describes a prospective vendor being asked to spend more than $1 million on a secure room before the sale closed. [Constantin](https://sarahconstantin.substack.com/p/the-great-data-integration-schlep)
- Qureshi: Palantir’s answer to access fights was to build security controls into the integration layer — RBAC, row-level policies, markings, audit trails

Defense-specific clearance, DFARS, and contractor-accompanying-the-force rules are in [11-defense-government-and-dual-use.md](11-defense-government-and-dual-use.md). The sourced constraint record, including IAM, FedRAMP/IL5/IL6, HIPAA/PCI/GDPR/DPDP, devices, IP, and screening, is in [20-security-compliance-legal-operational-constraints.md](20-security-compliance-legal-operational-constraints.md).

## Internal FDE

The buyer-side counterpart is growing.

- Anthropic’s Frontier Academy trains customer and partner engineers to lead Claude deployments inside their own organizations. First cohorts included Accenture, Bain, Capgemini, Deloitte, McKinsey, Morgan Stanley, Commonwealth Bank of Australia, and Novo Nordisk. [Anthropic](https://www.anthropic.com/news/claude-frontier-academy)

Named 2026 internal or buyer-side seats, from live or recently indexed posts. Job posts expire. Closed posts are hiring evidence, not currently open roles.

| Employer | What the posting says | Source |
| --- | --- | --- |
| Great-West Lifeco | Building an FDE team of about 35; pods of 3–5; embed with a segment; leave systems others can run. Jobs.ca reproduction, 11 Dec 2026 | [Jobs.ca](https://www.jobs.ca/great-west-lifeco-inc/jobs/forward-deployed-engineer-waterloo-on-49e0b2f2e76c) |
| Citi | VP FDE, New York; embed with business and data teams; evals as CI/CD gates; feed field learning into reusable platform components. $142,320–$213,480. Anticipated close 21 Dec 2026; page still rendered 30 Dec | [Citi careers](https://jobs.citi.com/job/new-york/vice-president-forward-deployed-engineer/287/104609916992) |
| Citi | Forward Deployed AI Engineer, AVP, New York; embedded in Line of Business pods; eval testbeds and CI/CD gates. $121,200–$181,800. Close 29 Jan 2027 | [Citi AVP](https://jobs.citi.com/job/new-york/forward-deployed-ai-engineer-assistant-vice-president/287/102161077184) |
| Citi | Senior Forward Deployed Engineer, VP, London; posted 30 Dec 2026; observe traders, bankers, and analysts; 7+ years. Pay not printed on the London page | [Citi London](https://jobs.citi.com/en/job/london/senior-forward-deployed-engineer-vice-president/287/102205692176) |
| Goldman Sachs | Core Engineering Shared Services AI “operates as an internal forward-deployed AI engineering function”; knowledge transfer into long-term engineering ownership. Bengaluru VP | [Goldman Sachs](https://higher.gs.com/roles/185534) |
| Target | Embed with internal engineering and product teams; turn patterns into reusable components. $98,000–$176,000 | [Target careers](https://corporate.target.com/jobs/w54/28/sr-engineer-forward-deployed-engineer-fde-ai-platforms-team) |
| Novartis Data42 | Embedded delivery on Palantir Foundry. $160,300–$297,700 | [Novartis Workday](https://novartis.wd3.myworkdayjobs.com/en-US/Novartis_Careers/job/Forward-Deployed-Engineer--FDE--Data42_REQ-10079404) |
| Pfizer Sanford | Manager, Forward Deployed Engineering for site operations; Power BI, Power Automate, Copilot Studio. Closer to site digital / low-code FDE than Palantir-style platform FDE. $99,200–$165,400 | [Pfizer Workday](https://pfizer.wd1.myworkdayjobs.com/pfizercareers/job/united-states---north-carolina---sanford/manager--forward-deployed-engineering_4969616-2) |
| NVIDIA Operations | Internal FDE on Foundry/AIP for NVIDIA’s own supply chain. Santa Clara base $217,500–$416,000. Posting said applications accepted at least until 29 Nov 2026; body still readable 30 Dec | [NVIDIA](https://jobs.nvidia.com/careers/job/893398512598) |
| Apple | Internal Forward Deployed Software Engineer seats embedding with Apple engineering teams | [Apple 200693427](https://jobs.apple.com/en-us/details/200693427/forward-deployed-software-engineer-platforms-engineering-enterprise-technology-services) |
| Microsoft | Internal Principal FDE for Silicon, Cloud Hardware, and Infrastructure Engineering. Page said no longer accepting applications on 30 Dec 2026 | [Microsoft careers](https://apply.careers.microsoft.com/careers/job/1970393557131934) |
| BCBSRI | Internal FDE; knowledge transfer so internal teams can run the system; HIPAA. $116,900–$187,100 | [BCBSRI Workday](https://bcbsri.wd1.myworkdayjobs.com/en-US/BCBSRICareers/job/Forward-Deployed-Engineer_JR100534) |
| Prologis | First FDE hire; 9–12 month domain assignment “without creating permanent embedded support”; success includes scaling “without creating fragmented architecture, unmanaged technical debt or permanent custom-support obligations.” $200,000–$285,000. Apply-by date 17 Feb 2027 | [Prologis Workday](https://prologis.wd5.myworkdayjobs.com/en-US/Prologis_External_Careers/job/Lead-Forward-Deployed-Engineer_R6794-1) |

NVIDIA and Palantir announced on 10 September 2026 that the Foundry/AIP stack was “first being deployed within NVIDIA’s supply chain,” retaining “control and ownership of proprietary data.” Buyer reading: NVIDIA used a vendor platform, then hired internal Foundry FDEs to own the operating system of the supply chain. NVIDIA also hires external Senior FDEs for open models; those are vendor-side roles. [NVIDIA Newsroom](https://nvidianews.nvidia.com/news/nvidia-and-palantir-bring-sovereign-intelligence-to-critical-supply-chains)

JPMorgan Chase uses adjacent titles more than “FDE.” An Applied AI Deployment Strategist posting says the hire will embed with business teams and turn opportunities into production AI solutions, and prefers forward-deployed experience. Treat JPMorgan as mixed. [JPMC](https://jpmc.fa.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1001/job/210804087)

Disney posted a Forward Deployed Engineer seat in Glendale on 10 December 2026. The work is internal enterprise AI applications with Disney stakeholders, office Monday–Thursday, hiring range $119,200–$159,800. Preferred qualifications include “Forward-deployed engineering or similar experience.” This is an internal buyer-side seat, not a vendor embed. A sibling Senior Forward Deployed Engineer post, same date, lists $144,100–$193,200 and asks 5+ years. Disney also posted Forward Deployed Product Engineer and Senior Forward Deployed Product Engineer seats. Those are product-manager tracks, not engineering embeds. [Disney FDE](https://www.disneycareers.com/en/job/glendale/forward-deployed-engineer/391/104435077584), [Disney Sr FDE](https://www.disneycareers.com/en/job/glendale/sr-forward-deployed-engineer/391/104435074880), [Disney FD Product Engineer](https://www.disneycareers.com/en/job/glendale/forward-deployed-product-engineer/391/103255533904)

Additional internal seats verified live on 30 December 2026. These are hiring evidence, not a headcount.

| Employer | What the posting says | Source |
| --- | --- | --- |
| Citi | Senior Forward Deployed AI Engineer, VP; embed with line-of-business squads. $142,320–$213,480. Close 29 Jan 2027 | [Citi](https://citi.eightfold.ai/careers/job/859038455859) |
| Target | Principal Engineer, AI Platform FDE and AI Builder Experience. $168,000–$356,000. Deadline 14 Jan 2027 | [Target](https://corporate.target.com/jobs/w54/23/principal-engineer-ai-platform-forward-deployed-engineering-and-ai-builder-experience-remote-el) |
| Morgan Stanley | Applied AI FDE; 1–3 month partner-team engagements; leave when the team can deploy, evaluate, and upgrade without the FDE. $120,000–$170,000 | [Morgan Stanley](https://morganstanley.eightfold.ai/careers/job/549801368453) |
| Mastercard | Manager, Forward-Deployed AI Engineer; embed with business units; success is teams that can build without the engineer. Purchase/Arlington $161,000–$266,000. Atlanta $140,000–$231,000 | [Mastercard](https://careers.mastercard.com/us/en/job/R-295497/Manager-Forward-Deployed-AI-Engineer-%E2%80%94-AI-Mobilization-Transformation) |
| PenFed | Internal FDE working with PenFed teams and Salesforce vendor pods; aim to depend less on external pods. $69,000–$146,491 | [PenFed](https://careers.penfed.org/jobs/forward-deployed-engineer-ai-agentforce-mc-lean---virginia---2026-11698-jobs) |
| Fannie Mae | Palantir Forward Deployed Engineer on Foundry for internal business users. $123,000–$161,000 | [Fannie Mae](https://fanniemae.wd1.myworkdayjobs.com/en-US/FannieMaeCareers/job/Senior-Associate---Palantir-Forward-Deployed-Engineer_JR2961-1) |
| New York Life | Senior Associate FDE embedded with transformation teams. $124,000–$177,000 | [New York Life](https://careers.newyorklife.com/careers/job/44875397) |
| HCA Healthcare | Internal FDE with clinical, operational, and product teams. 10+ years; FHIR/HL7 preferred; PHI/HIPAA-aligned practices preferred; occasional travel. Pay not listed | [HCA](https://careers.hcahealthcare.com/jobs/18554657-forward-deployed-engineer) |
| FCCI | Internal P&C FDE-AI, Sarasota; regulated enterprise; underwriting/claims processes; partner with Risk and Compliance. $118,864–$183,051. Posted 26 Oct 2026 | [FCCI](https://recruiting.ultipro.com/FCC1000FCCI/JobBoard/2c77d453-c919-41f8-8882-b2de7a1c068a/OpportunityDetail?opportunityId=e95e08c4-f599-4f9c-9b41-c19af8b64905) |
| Sargent & Lundy | Internal FDE for SLC consulting; thermal, solar, wind, storage; engineers remain responsible for technical judgments. $70,510–$103,820. No visa sponsorship. Posted about 7 days before 30 Dec 2026 | [Sargent & Lundy](https://sargentlundy.wd503.myworkdayjobs.com/en-US/SargentLundyCareers/job/Forward-Deployed-Engineer---SLC_JR-2026-31063) |
| McKesson | MT Labs FDE for internal McKesson teams. $157,500–$262,500 | [McKesson](https://mckesson.wd3.myworkdayjobs.com/en-US/External_Careers/job/Forward-Deployed-Engineer--MT-Labs_JR0156016) |
| insitro | Senior FDE, Internal AI Systems, for People, Finance, and G&A. $191,000–$204,000 | [insitro](https://jobs.ashbyhq.com/insitro/4a51fc33-8153-408e-aa48-05fef4afd7b2) |
| Ford Energy | Advanced-manufacturing FDE; embed with plant teams. $115,000–$192,900 | [Ford](https://www.careers.ford.com/en/job/dearborn/forward-deployed-engineer-advanced-manufacturing-ford-energy/48560/104473835328) |
| SharkNinja | Internal transformation FDE. $180,000–$300,000 | [SharkNinja](https://job-boards.greenhouse.io/sharkninjaoperatingllc/jobs/4723152006) |
| Intuit | Staff FDE, AI-Powered Work; embed with internal enterprise functions. Mountain View $202,500–$274,000 | [Intuit](https://jobs.intuit.com/job/mountain-view/staff-forward-deployed-engineer-ai-powered-work/27595/102340338848) |
| Coinbase | FDE, Finance, Office of the CTO; embed with FP&A and Treasury. SOX, segregation of duties, and human-in-the-loop as first-class design concerns. $218,025–$256,500 | [Coinbase](https://www.coinbase.com/careers/positions/8072932) |
| Reddit | Senior FDE, AI Enablement, for internal Sales, Marketing, BD, and Finance. $180,200–$252,300. Updated 29 Dec 2026 | [Reddit](https://job-boards.greenhouse.io/reddit/jobs/8301784) |
| Reddit | Lead FDE, AI Enablement. $194,600–$272,400. Same internal Ads Product & Engineering motion | [Reddit Lead](https://job-boards.greenhouse.io/reddit/jobs/8301736) |
| The Trade Desk | Sr FDE; internal AI solutions for Trade Desk teams; agents, MCP, adoption. $124,900–$228,900. Careers page dated 29 Dec 2026 | [Trade Desk](https://careers.thetradedesk.com/jobs/5297279007/sr-forward-deployed-engineer) |
| San Francisco | Mayor’s Office of Innovation FDE; embed with city departments. Broader than software engineering. $155,298–$195,338 | [SF careers](https://careers.sf.gov/role/?id=3743990017174286) |
| Stripe | Forward Deployed AI Accelerator, Marketing. Enablement-heavy internal seat, not titled FDE. $145,200–$217,800 | [Stripe](https://stripe.com/jobs/search?gh_jid=8395851) |
| Saab | Internal FDE in Common Tech / Product Tech, Solna; embed with Saab product teams so those teams can later run the tools. Closing 7 Jan 2027. May require security clearance | [Saab](https://arbetsformedlingen.se/platsbanken/annonser/31835572) |
| Tampa General Hospital | Analytics Forward Deployed Software Engineer 2; internal “customers”; Foundry or similar; WARP Agent Delivery Team; Tampa on-site; posted 17 Dec 2026 | [TGH](https://tgh.taleo.net/careersection/ex/jobdetail.ftl?job=687356) |

Caterpillar’s Forward Deployed Robotics seat is vendor-side field deployment at customer mines, not an internal buyer FDE. American Express and Barclays official pages were not confirmed live on 30 December; cite WSJ for the earlier hiring fact.

The Hartford Workday URL slug is `Forward-Deploy-Engineering---Talent-Community`. The live title on 30 December 2026 is **Staff Software Engineer – Talent Community**, $116,000–$174,000. Do not teach the slug as an FDE posting. [Hartford](https://thehartford.wd5.myworkdayjobs.com/en-US/Careers_External/job/Forward-Deploy-Engineering---Talent-Community_R2627952)

PNC Senior FDE – AI, American Express, and Barclays official pages returned 404 or were unconfirmed on 30 December. Schwab’s Director, AI FDE title was in an earlier FDE Council sample and was not found on schwabjobs.com that day. MUFG and 84.51° FDE posts had been removed. Those are hiring traces, not live openings.

UnitedHealth / Optum’s December 2026 “Forward Deployed Engineer” posting is client-facing work sold to payers and providers, not an internal buyer FDE. A Gurgaon Optum post dated 28 December 2026 asks 5+ years programming and 4+ years consulting, implements defined designs in client environments, and prefers healthcare privacy/compliance familiarity. Closer to implementation delivery than a Palantir Delta. [UnitedHealth U.S.](https://careers.unitedhealthgroup.com/en/job/united-states/forward-deployed-engineer-fde-remote/34088/96560793312), [UnitedHealth Gurgaon](https://careers.unitedhealthgroup.com/job/gurgaon/forward-deployed-engineer-fde-remote/34088/105153472640)

TechCrunch, citing Christian & Timbers, reported enterprises hiring internal FDEs so proprietary processes stay in-house. Christian: “Everybody’s concerned that if they give up their proprietary business processes, [the AI firms] can compete with them.” C&T is an executive-search firm. Its 2,000 / 17,000 / 2,100% figures are firm research, not audited labor statistics. C&T’s 18 June 2026 essay: “When the engagement closes, that knowledge leaves.” The same essay repeats Indeed’s 643-to-5,330 April figures; those Indeed numbers were later treated as indexed values, not raw counts. [TechCrunch](https://techcrunch.com/2026/07/30/forward-deployed-engineers-are-the-ai-industrys-latest-talent-obsession/), [C&T](https://www.christianandtimbers.com/insights/why-enterprises-are-building-internal-fde-teams)

WSJ, 3 November 2026, opened in full in a browser on 30 December 2026, named Target, Barclays, Bausch and Lomb, and American Express among companies advertising in-house FDE roles. Jeff Christian: “Every company is thinking, ‘We got to do this ourselves.’” The article also said Google and Accenture agreed to train up to 1,000 FDEs. Barclays and American Express live employer pages were not confirmed on 30 December; cite WSJ for the hiring fact. [WSJ](https://www.wsj.com/cio-journal/demand-for-forward-deployed-engineers-is-leading-to-1-5-million-paychecks-c1cd713a)

EY US created Assurance FDEs inside audit engagement teams, with a stated path from client-specific work into the EY Canvas platform. [EY](https://www.ey.com/en_us/newsroom/2026/11/ey-us-introduces-assurance-forward-deployed-engineers)

Forrester’s Ashutosh Sharma called vendor FDEs “training wheels” that work only if someone eventually takes them off, and wrote that the real future of FDEs is on the buyer’s payroll. The same 30 July 2026 blog describes a three-layer market: platform providers optimizing for consumption and stickiness, model providers for effectiveness, and service integrators for reach. It cites Uber building internal agentic pods rather than renting them. Uber’s cycle-time figures are Forrester’s reporting of Uber’s account, not an independent audit. [Forrester](https://www.forrester.com/blogs/forward-deployed-engineers-are-the-training-wheels-for-ai-reinvention/)

Internal FDE is how a buyer absorbs a vendor engagement. Without an internal owner, Gartner’s exit phase fails.

FDE Council, 5 December 2026: 434 vendor/consultancy FDE-family postings versus 15 in-house postings in 90 days. Authors say do not read 434:15 as a market ratio; the in-house count is a floor. In-house roles skew senior. In the small full-text sample, 65% of consultant postings mention travel and 0 of 7 in-house postings do. [FDE Council](https://www.fdecouncil.com/research/in-house-vs-consultant-fde/)

Internal FDE can recreate the same failure mode inside the firm: permanent glue, no handover, shadow IT. Prologis’s posting is unusually explicit about avoiding that. Buyer-side work can also be enablement rather than engineering, which is a different job under the same title.

## Partner-delivered FDE

Accenture markets Reinvention Deployed Engineering and a Microsoft FDE practice. Deloitte publishes a 3 days / 3 weeks / 3 months cadence. DXC’s June 2026 Anthropic alliance said DXC would train “tens of thousands” of Claude-certified FDEs. That is announced intent, not a verified deployed headcount. Cognizant’s July 2026 release committed to 5,000 Frontier Certified Engineers and 10,000 Frontier Business Operators, and said those roles are set apart from FDEs by permanence and domain depth. Ask partner FDEs for named engineers, post-go-live ownership, and what the client team can run after the pod leaves. Sources: [Accenture](https://www.accenture.com/en/services/cloud/application-transformation/reinvention-deployed-engineering), [Deloitte](https://www.deloitte.com/us/en/services/consulting/services/forward-deployed-engineering.html), [Anthropic / DXC](https://www.anthropic.com/news/dxc-anthropic-alliance), [Cognizant](https://news.cognizant.com/2026-07-09-Cognizant-to-scale-to-5,000-Frontier-Certified-Engineers-and-10,000-Frontier-Business-Operators).

## When a buyer should not hire vendor FDEs

McGrew: if a standard product can already scale to every customer, do not adopt the FDE strategy. First Round, 24 February 2026: FDE is “definitionally an upmarket motion”; do not use it if the end state is product-led growth freemium; implementation or configuration is not FDE; if the founder wants closed deals or demos, they probably want someone closer to sales. Gartner: once scope is clear, a traditional services or partner model may be cheaper and more predictable. OpenAI: if existing capabilities already solve the problem, an FDE is typically not needed. C&T, writing as a recruiter: a company running a single AI initiative is generally better served by external deployment partners; internal teams pay off when multiple deployments are running or planned across more than one function. [First Round](https://review.firstround.com/so-you-want-to-hire-a-forward-deployed-engineer/), [C&T](https://www.christianandtimbers.com/insights/why-enterprises-are-building-internal-fde-teams)

## Reading rule

A deployment is successful when the customer can run and change the system. Implementation completion is an earlier milestone.
