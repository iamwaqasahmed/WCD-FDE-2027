# Employer landscape

Job posts expire. Figures below are snapshots. Company-level hiring detail lives in files 12 and 14. This file compares operating models.

## Five models, not one job

By late 2026 the title covers at least five operating models. A sixth pattern is the consultancy FDE.

1. **Platform Delta.** Palantir. Engineers sit in Business Development, deploy Foundry/Gotham/AIP for one customer, and are measured on that customer’s outcome. Field work is supposed to come back as platform capability.
2. **Lab FDE plus a separate deployment company.** OpenAI and Anthropic keep a smaller internal FDE / Applied AI motion tied to Product and Research, then scale implementation through a subsidiary or partner firm. Internal FDE is reserved for problems where the path to production is still uncertain.
3. **Hyperscaler deployment org.** AWS, Google Cloud, and Microsoft embed engineers after commitment, sell time-boxed or outcome-based engagements, and claim the customer should be able to run the system afterward. Microsoft says the work “goes beyond” the FDE label; its job posts still use FDE.
4. **Data-platform and incumbent SaaS FDE.** Databricks FDEs sit in Professional Services and are billable. Snowflake Frontier Engineering sits in Engineering and sells outcome-based AI delivery. Salesforce and ServiceNow embed builders in customer environments.
5. **Application FDE, often under another title.** Ramp, Glean, Cognition, and SpaceXSI embed engineers to make a product work in a messy workflow. Sierra uses Agent Engineer. Harvey uses Legal Engineer and Forward Deployed Finance Engineer. Ode hires Member of Technical Staff.
6. **Consultancy FDE.** Accenture, Deloitte, KPMG, Infosys, TCS, and Chinese cloud vendors. High posting volume. The product-feedback loop is weaker or absent. Lightcast via CNBC counted Deloitte 872 and Accenture 688 unique U.S. FDE postings in January–September 2026, ahead of Google’s 499. [CNBC](https://www.cnbc.com/2026/10/15/aws-anthropic-racing-to-deploy-army-of-specialized-ai-engineers.html)

Orosz’s 2025 taxonomy had three types. The 2026 market added deployment armies and services-scale retitling. His November 2026 update: at many companies the role is now an “AI-pilled solutions architect + product engineer combo,” and platform contribution rarely happens. [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers)

## Four jobs under one title

Reading the org line matters more than reading the title.

| Job | Typical employers | What the work usually is |
| --- | --- | --- |
| Builder FDE | Palantir, OpenAI, Anthropic FDE, Google Cloud FDE, Snowflake, Ramp, Scale, ServiceNow | Write production software in the customer environment and own an outcome |
| Adoption FDE | Cognition U.S. post; parts of Salesforce | Deploy, integrate, and drive utilization of an existing product |
| Domain FDE | Harvey Legal Engineer; Forward Deployed Finance Engineer | Licensed lawyers or deal professionals, not software engineers |
| Services FDE | Databricks billable FDE; Accenture; Deloitte; DeployCo; Ode | Scoped delivery, often with engagement managers or partner co-delivery |

## Org placement changes the job

| Placement | Employers | What that usually means |
| --- | --- | --- |
| Business Development | Palantir Deltas | Outcome ownership for one customer; paired with Echo / Deployment Strategists |
| Applied AI / FDE team, close to Product and Research | OpenAI internal FDE; Anthropic FDE | Frontier problems; eval-driven feedback to models and products |
| Standalone deployment subsidiary | OpenAI Deployment Company; Ode with Anthropic | Scaled implementation; still claims a product/research line back |
| GTM / Sales | Google Cloud FDE; Anthropic Staff FDE; Salesforce FDE; Harvey Legal/Finance Engineers | Post-sale build, often after a technical win |
| Professional Services | Databricks FDE | Billable delivery, accelerators, partner co-delivery |
| Engineering | Snowflake Frontier Engineering; Ramp Core FDE; Cohere FDE; Sierra Agent Engineers | Customer-facing builders inside the product org |
| Customer Engineering | Cognition | Adoption, pilots, integrations, roadmap input |
| Solutions | Mistral Applied AI / FDE MLE | Pre-sale through production |
| Services firm | Accenture Reinvention Deployed Engineering; Deloitte FDE | Client-embedded pods, process redesign, platform-powered delivery |

## Palantir

Still the reference employer. Deltas deploy Gotham and Foundry; Echoes own problem framing and adoption. Government roles often require clearance. Related titles include Forward Deployed Infrastructure, Enablement, AI, Reliability, and Security.

AIP bootcamps are the compressed commercial version: customers build a use case on their own data with Palantir engineers in days. [AIP Bootcamp](https://www.palantir.com/platforms/aip/bootcamp/)

Sankar’s 2026 claim is that imitators copy the role and miss the strategy. Palantir’s Q2 2026 rhetoric that “only Palantir has FDEs” is company positioning. Test it against the four-part functional test, not against the slogan.

In Q3 2026 Palantir reported U.S. commercial revenue of $984 million, up 148% year over year, surpassing U.S. government revenue for the first time. That is evidence of commercial scale. It is not an FDE productivity metric. [Palantir IR](https://investors.palantir.com/news-details/2026/Palantir-Reports-Q3-2026-U-S--Comm-Revenue-Growth-of-148-YY/)

## OpenAI

Colin Jarvis founded the internal FDE team in early 2025. His October 2026 essay is the primary operating account: start with the outcome; make the team obsolete; when models cannot yet do the job, FDE frames the gap and Research closes it. [What FDE means at OpenAI](https://openai.com/index/forward-deployed-engineering-means/)

OpenAI now runs two related motions:

- **Internal FDE**, connected to Product and Research. Public FAQ: FDEs do not provide professional services; they complement GTM where the path to production is uncertain. If existing capabilities already suffice, an FDE typically isn’t needed. [OpenAI FDE business page](https://openai.com/business/forward-deployed-engineering/)
- **OpenAI Deployment Company / DeployCo**, majority-owned by OpenAI, launched 11 May 2026 with more than $4 billion from a TPG-led group, and an agreement to acquire Tomoro (~150 FDEs and deployment specialists), subject to closing. On 8 July 2026 DeployCo described Tomoro as a recent acquisition and announced an agreement to acquire Northslope, still described as subject to closing. Later secondary claims that UK filings show Northslope closed were not independently opened in this pass. Typical engagement: diagnostic, priority workflows, then production systems. Live DeployCo FDE post, 30 December 2026: 4+ years, up to 50% travel, $170,000–$400,000 plus equity. Internal SF FDE still asks 5+ years. [OpenAI](https://openai.com/index/openai-launches-the-deployment-company/), [DeployCo, 8 July 2026](https://deploy.co/news/the-openai-deployment-company-to-acquire-northslope), [DeployCo FDE US](https://deploy.co/careers/forward-deployed-engineer-us-new-york)

Jarvis told Orosz that Solutions Architects rarely write code on customer infrastructure, while FDEs do, and treat delivery as production plus holding eval performance.

Live SF posting language in December 2026: discovery through production, 5+ years, travel up to 50%, $185,000–$300,000 plus equity. Re-open the live post before teaching the band.

## Anthropic

Anthropic FDE posts place the engineer with strategic customers, building production Claude applications, MCP servers, sub-agents, and agent skills, and codifying patterns back to Product and Engineering. Travel about 25% on the U.S. post reviewed. [Greenhouse](https://job-boards.greenhouse.io/anthropic/jobs/5302966008)

Anthropic’s scale strategy is different from OpenAI’s:

- Internal FDE and Applied AI for strategic deployments.
- **Ode with Anthropic**. The joint venture was announced in May 2026; Fractional AI was acquired in May; the Ode brand launched 15 July 2026. Built on Fractional AI, about 100 engineers at launch, Claude-first but not Claude-only. Live Ode Member of Technical Staff post: 8+ years; small teams of 2–5 engineers and a PM; roughly 75% in code and 25% with clients; 4 days in office. [Ode](https://www.ode.com/press/anthropic-blackstone-and-hellman-friedman-introduce-ode-with-anthropic-an-enterprise-ai-services-firm), [TechCrunch](https://techcrunch.com/2026/07/15/anthropic-blackstone-bet-the-next-trillion-dollar-ai-business-is-implementation-not-models/), [Ode MTS](https://jobs.ashbyhq.com/odewithanthropic/0d49754d-051e-4fb4-8bd3-0152ded416b8)
- **Claude Frontier Academy**, 2 October 2026: nomination-only residency for customer and partner engineers, target 10,000 by end of 2027. This trains buyer-side and SI talent rather than only hiring vendor FDEs. [Anthropic](https://www.anthropic.com/news/claude-frontier-academy)

## Hyperscalers

**Google Cloud** distinguishes Customer Engineers (pre-sale technical win) from FDEs (post-commitment embedded builders). Kurian announced expanded FDE hiring in May 2026. CNBC later reported Accenture and Google Cloud building a 1,000-person FDE workforce. CRN reported on 11 November 2026 that Google was directing its $750 million partner fund toward partners building FDE capacity around Gemini, with free FDE training. [CRN](https://www.crn.com/news/cloud/2026/google-cloud-s-750m-partner-bet-scaling-gemini-ai-with-fdes)

**AWS** announced a $1 billion FDE organization on 30 June 2026. The model is agentic-first, compressed timelines, and customer self-sufficiency. The service page describes 45-day sprints under FDE Terms, a fixed sprint price, and an agentic system the customer keeps in its own account. Named early customers included the NFL, NBA, Allen Institute, Ricoh, Cox Automotive, and Southwest. A November 2026 update said the organization had expanded to 15 countries. AWS also cites Generative AI Innovation Center work since 2017 as a precursor. [AWS](https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers), [AWS FDE](https://aws.amazon.com/ai/forward-deployed-engineering/)

**Microsoft** announced Frontier Company on 2 July 2026, led by Rodrigo Kede Lima. Althoff wrote that the effort “goes beyond what has been labeled as Forward Deployed Engineering.” Named customers included LSEG, Land O’Lakes, Unilever, and Novo Nordisk. Microsoft cited FDE partnerships with Accenture, Capgemini, EY, KPMG, and PwC, and a non-negotiable that customer IP is not used to commoditize the customer. GeekWire noted that much of the 6,000 already worked at Microsoft. On 12 November 2026 Microsoft said Frontier had engaged nearly 500 projects with over 200 customers in 28 countries, and that customer pages still name Microsoft FDE teams. [Launch](https://blogs.microsoft.com/blog/2026/07/02/microsoft-frontier-company-ai-engineering-that-amplifies-and-protects-your-intelligence/), [November update](https://blogs.microsoft.com/blog/2026/11/12/from-ai-ambition-to-business-impact/)

On 29 November 2026 AWS launched an FDE Competency for partners, with 22 launch partners including Accenture, Deloitte, IBM, Infosys, PwC, and TCS. Engagements are designed to reach production in 45–90 days and leave a system the customer can run. [AWS](https://aws.amazon.com/blogs/apn/aws-forward-deployed-engineering-competency/) On 1 December 2026 AWS and OpenAI announced joint FDE staffing inside the customer’s AWS environment. [AWS](https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai)

Workday’s 24 November 2026 earnings call described increasing FDE investment inside Product and Technology, about 50 core-engineering FDEs, and a plan to scale an Accenture FDE program to more partners. [Workday transcript](https://www.roic.ai/quote/WDAY/transcripts/2027-year/3-quarter) Persistent Systems announced a Microsoft FDE programme on 1 December 2026; investment and headcount were not disclosed. [AIM](https://analyticsindiamag.com/ai-news/persistent-launches-forward-deployed-engineering-programme-with-microsoft)

EY US announced Assurance Forward Deployed Engineers on 19 November 2026, embedding engineers on audit teams and feeding proven work into EY Canvas. That is an internal professional-services FDE, not a lab seat. [EY](https://www.ey.com/en_us/newsroom/2026/11/ey-us-introduces-assurance-forward-deployed-engineers)

## Data platforms and applications

**Databricks** runs FDE and AI FDE teams inside professional services. The live FDE post says “FDEs are billable,” asks 5+ years, and lists about 20% travel. The June 2026 FDE blog says the org formalizes work Professional Services had already been doing and brings PS “under one roof,” with an “R&D interlock” when the platform cannot yet do the job. [Databricks FDE](https://databricks.com/company/careers/open-positions/job?gh_jid=8984921002), [Databricks FDE blog](https://www.databricks.com/blog/forward-deployed-engineering-delivering-business-outcomes-ai)

**Snowflake** Frontier Engineering sits in Engineering. Posts emphasize LLM/RAG/agents, evals, golden datasets, and at least 25% onsite time. Staff FDE posts add pre-sale scoping and a duty to push back on unrealistic commitments.

**Ramp** published the best first-party scaleup operating essay: full-lifecycle ownership, pods, always be scoping, generalize. AI Solutions pairs an engineer with an AI Solutions Strategist. [Ramp](https://engineering.ramp.com/post/forward-deployed-engineering)

**Salesforce** Agentforce FDE posts sit in Sales. The Agentforce Orchestration post describes a pod with a Deployment Strategist and specialized AI engineers, 3+ years, and 25–30% travel. Batteries Plus is a named FDE case: a three-person pod of two FDEs and a deployment strategist scaled a partner-built pilot. [Salesforce FDE](https://www.salesforce.com/company/careers/jobs/JR357427/forward-deployed-engineer-fde-agentforce-orchestration/), [Batteries Plus](https://www.salesforce.com/blog/batteries-plus-agentforce/)

**ServiceNow** Applied AI FDE sits in Engineering, Product, & Tech. The Santa Clara post asks 10+ years of software engineering, including 2+ years customer-facing, and up to 30% travel. [ServiceNow FDE](https://careers.servicenow.com/jobs/jbr0002593/forward-deployed-solution-engineer-applied-ai-fde/)

**Glean** Founding FDE is 0-to-1 product creation with C-suite customers, paired with a Forward Deployed PM. The post says the engineer will not be configuring existing products, and that “the best of what you build ships to every Glean customer.” 4+ years; 25–50% travel. [Glean founding FDE](https://job-boards.greenhouse.io/gleanwork/jobs/4651990005)

**Cognition** FDE sits in Customer Engineering. The U.S. post leans toward demos, pilots, integrations, and adoption of Devin. The Federal post is more explicit about shaping the product. Travel 25–50%. Wayfair’s case study names Cognition FDE Sam Fertig and says missing capabilities were later built. [Cognition FDE US](https://jobs.ashbyhq.com/cognition/d72d584c-bb11-4b6a-b043-d81425ea884a), [Wayfair](https://devin.ai/customers/wayfair)

**Sierra** uses **Software Engineer, Agent**. Natalie Meurer told Latent Space that Sierra chose “agent engineer” so the title describes the technical work, not only customer obsession. The live post owns the Agent Development Life Cycle from pilot through production. Agent Engineer posts are onsite at Sierra offices; customer-site travel percentage is not stated. [Sierra Agent Engineer](https://jobs.ashbyhq.com/Sierra/e9f5fdb6-91ee-4c55-9230-41ec8865650e/), [Latent Space / Meurer](https://latent.space/p/forward-deployed-engineers-aiewf/)

**Harvey** uses Legal Engineer and Forward Deployed Finance Engineer. These are domain jobs on the Sales / GTM team. The Toronto Legal Engineer post requires a practicing certificate and 3+ years as a qualified lawyer. The Real Estate Finance Engineer post requires 3+ years of principal-side deal work; engineering is not required. Travel is about 2–3+ trips per month. Harvey’s founding software FDE posting was closed. [Harvey Legal Engineer](https://jobs.ashbyhq.com/harvey/eab239f7-11b5-4033-aa51-001a5423e7e1), [Harvey Finance Engineer](https://jobs.ashbyhq.com/Harvey/576271e5-a578-40de-8706-b8d932b5788c)

**Scale AI** runs two tracks: Frontier Agents Engineer (Forward Deployed Engineering), 4+ years, Engineering; and Forward Deployed Software Engineer, Public Sector, 5+ years and TS/SCI. [Scale Frontier Agents](https://scale.com/careers/4694861005)

**SpaceXSI** FDE posts now carry the earlier Cursor FDE job text: embed, ship production agents on Grok, harden with evals, leave the customer able to run the system. SF post: 5+ years, office onsite, $235,000–$320,000. Cursor’s careers page showed no open positions on 30 December 2026, and the Cursor FDE URL returned 404. [SpaceXSI FDE](https://job-boards.greenhouse.io/spacex/jobs/8946141002), [Cursor careers](https://cursor.com/careers)

## Consultancies and Indian IT

Accenture, Deloitte, KPMG, and PwC adopted the label. Accenture job text has said “This is not a consulting role,” while sitting inside a services firm. A live Full Stack FDE Manager post asked 5+ years of engineering plus 5+ years leading teams, process-domain depth, and 25–75% travel. That tension is exactly what Gartner later named FDE-washing. [Accenture FDE Manager](https://www.accenture.com/us-en/careers/jobdetails?id=R00371784_en)

Deloitte’s FDE service page publishes a cadence: 3 days to a clear use case, 3 weeks to a working prototype, 3 months to production. Named stories include a Fortune 500 biopharma LLM brand-visibility platform in 90 days and a U.S. life-insurer suitability-review agent in 10 weeks. Those are company-reported. [Deloitte FDE](https://www.deloitte.com/us/en/services/consulting/services/forward-deployed-engineering.html)

Indian IT announced scale targets in July 2026: Infosys 6,000 “frontier engineers”; TCS 1–1.5% of associates, about 5,900–8,900 people. Cognizant committed to 5,000 Frontier Certified Engineers and 10,000 Frontier Business Operators, and said those roles are set apart from FDEs. Wipro’s CEO said an AI-native unit had over 2,000 engineers, including FDEs, without saying how many were FDEs. UnearthInsight estimated about 900 experienced FDEs in India against about 4,650 announced roles by 2027, and said 75–80% of Indian jobs labelled FDE are really solutions or implementation roles. Those headcount plans are announcements, not proof of Palantir-style product FDEs. [Moneycontrol](https://www.moneycontrol.com/news/business/information-technology/infosys-to-hire-6-000-forward-deployed-engineers-over-the-next-few-years-ceo-parekh-13982062.html), [Indian Express / Reuters](https://indianexpress.com/article/technology/artificial-intelligence/indias-tata-consultancy-services-plans-up-to-8900-ai-deployment-engineers-seeks-ai-acquisitions-10783755/), [Cognizant](https://news.cognizant.com/2026-07-09-Cognizant-to-scale-to-5,000-Frontier-Certified-Engineers-and-10,000-Frontier-Business-Operators), [Hindu BusinessLine](https://www.thehindubusinessline.com/info-tech/india-emerges-as-key-fde-talent-hub-as-ai-deployment-demand-outpaces-supply/article71481186.ece)

## China

The first corpus under-covered China. By December 2026 Chinese employers were posting 前线部署工程师 and 前沿部署工程师 at ByteDance / Volcano Engine, Alibaba Cloud, Tencent Cloud, MiniMax, Baidu, Ant, Meituan, and Siemens China. Duties typically combine customer-site AI delivery, integration, and feedback into a platform. Some Tencent titles mix FDE with consultant or architect language. Aggregators listed dozens to hundreds of China-located ads; those counts are indexes, not a census. Specimen: [Siemens XAgent FDE, Beijing](https://jobs.siemens.com/zh_CN/externaljobs/JobDetail/527014), [MiniMax FDE](https://vrfi1sk8a0.jobs.feishu.cn/index/position/7641891406751287603/detail).

## How employers differ on the product loop

| Employer | What first-party sources emphasize |
| --- | --- |
| Palantir | Field work productized into Foundry; FDE as R&D sensor |
| OpenAI | Eval-driven feedback to Product and Research; raise the floor for the next customer |
| Anthropic | Codify patterns; partner, Ode, and academy scale |
| Databricks | Billable delivery plus accelerators; R&D interlock when the platform cannot yet do the job |
| Snowflake | Field-tested innovations return to the core platform; evals and golden datasets |
| Ramp / Glean | Generalize customer work into product; Glean: what works in the field becomes what Glean ships |
| AWS | Customer self-sufficiency; 45-day sprints; system the customer keeps |
| Microsoft Frontier | Industry experts plus engineering; protect customer IQ |
| Salesforce / ServiceNow | Field-to-product feedback listed as a duty; Salesforce pods include a Deployment Strategist |
| Cognition | U.S. post leans adoption; Wayfair case says a missing capability was later built |
| Consultancies / Indian IT | Reuse across clients; implementation capacity at services scale |
| Gartner’s warning | Through 2028, <20% of FDE engagements turn recurring needs into core product |

## Reading rule

Classify a posting by operating model, org placement, job type (builder, adoption, domain, or services), code ownership, and whether field learning can change the product. The title alone does not answer those questions.
