# Employer landscape

This file records how different employers define and staff forward-deployed work. Job posts expire. Figures below are snapshots from pages read in this research pass or from dated reporting.

## Pattern: four operating models

Gergely Orosz proposed three FDE types in 2025: embedding into traditional enterprises, AI-vendor “agent engineer” work, and B2B scaleup integration. By late 2026 a fourth type is visible: **hyperscaler and consultancy deployment armies**.

1. **Platform FDE** — Palantir, Databricks, Snowflake. Configure and extend a product platform.
2. **Lab / model FDE** — OpenAI, Anthropic, Cohere, Mistral, xAI/SpaceXSI. Build production systems on frontier models inside customer environments, and feed research.
3. **Application FDE** — Ramp, Glean, Harvey, Sierra, Cursor, Cognition. Win enterprise by making a specific product work in a messy workflow.
4. **Deployment organization** — OpenAI Deployment Company, Ode with Anthropic, AWS FDE, Microsoft Frontier Company, Accenture/Deloitte/KPMG practices. Scale implementation as a business.

## Palantir

Still the reference employer. Fortune reported in September 2026 that Palantir had around four dozen open forward-deployed positions, including client-specific work with Intel, NATO, and Norway. Palantir’s Lever board lists FDSE roles for commercial, U.S. government, Warp Speed manufacturing, new grads, and internships. Government roles often require clearance.

Related Palantir titles include Forward Deployed Infrastructure, Enablement, AI, Reliability, Security, and SRE. Enablement engineers sit with customer-success teams and can be on 24/7 incident rotation. Source: primary-source memo citing Palantir Lever postings retrieved 29 August 2026, plus live Lever listings.

AIP bootcamps are the compressed commercial version of deployment. Palantir’s Q2 2024 earnings materials said bootcamps had been completed with 1,025+ organizations. Later investor releases describe bootcamp-to-contract conversions, including Nebraska Medicine and FIS.

## OpenAI

Colin Jarvis founded OpenAI’s FDE team in early 2025. By August 2025 the team had grown from two people to more than ten across New York, San Francisco, Dublin, London, Munich, Paris, Tokyo, and Singapore. Source: [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers).

By October 2026 Jarvis published [What FDE means at OpenAI](https://openai.com/index/forward-deployed-engineering-means/). Key operating claims:

- Start with the outcome, do what it takes, then scale.
- Make the team obsolete by raising the floor for the next customer.
- Example: semiconductor verification work reached production in 3–6 months, with reported ~48% time saved on directed test generation.
- Later, Codex-centered harnesses removed about 90% of custom code; a second team could be onboarded in a day after a two-month first deployment.
- When models cannot yet do the job, FDE frames the gap and Research closes it. A telecom voice deployment moved key evals from ~60% to 90%+ over six months.
- OpenAI Presence, enterprise voice and chat agents, grew out of field deployments.

Live SF posting (read December 2026): own discovery through production rollout; 5+ years; hybrid; travel up to 50%; $185K–$300K plus equity. Specialized FDE posts exist for financial services, AI infrastructure, and other verticals. International locations include London, Dublin, Zurich, Madrid, Munich, Paris, Tokyo, Seoul, Singapore, Sydney, and Abu Dhabi.

OpenAI still distinguishes Solutions Architects from FDEs. Jarvis told Orosz that SAs rarely write code on customer infrastructure and often work from anonymized data, while FDEs write on customer infrastructure and consider a project delivered when it is in production and holding eval performance.

On 11 May 2026 OpenAI launched the [OpenAI Deployment Company](https://openai.com/index/openai-launches-the-deployment-company/), majority-owned by OpenAI, with more than $4 billion of initial investment led by TPG, and an agreement to acquire Tomoro. Engagement shape, as described in the announcement: diagnostic, a few priority workflows, then FDEs design, build, test, and deploy production systems. Case studies on [deploy.co](https://deploy.co/) include BBVA and John Deere.

A later engineering-leadership interview reported the internal FDE org at about 140 people and the Deployment Company at about 200, with the internal team kept focused on product and research insight. Source: [Inside OpenAI’s Forward Deployed Engineer Role](https://newsletter.eng-leadership.com/p/inside-openais-forward-deployed-engineer), 15 August 2026. Treat headcount as reported, not audited.

## Anthropic

Anthropic FDE posts place the role on Applied AI. Responsibilities include building production applications with Claude inside customer systems, delivering MCP servers, sub-agents, and agent skills, white-glove deployment, and codifying patterns back to Product and Engineering. Requirements: 4+ years in a technical customer-facing role, production LLM experience, Python. Travel about 25%. Source: [Anthropic FDE posting](https://job-boards.greenhouse.io/anthropic/jobs/5302966008).

Compensation on U.S. posts has been reported in the $280,000–$320,000 range; London posts around £225,000–£255,000. Staff FDE and Staff FDE, Life Sciences exist. Locations include New York, San Francisco, Seattle, London, Paris, Munich, and Tokyo.

Anthropic also scaled partner delivery: a March 2026 partner-network investment, a June 2026 DXC alliance describing embedded FDEs, and the October 2026 Claude Frontier Academy. Ode with Anthropic is the separate implementation venture. TechCrunch reported about 100 engineers at launch, more than half former founders, Claude-first but not Claude-only.

## Google Cloud

Google distinguishes Customer Engineers (pre-sale technical win) from Forward Deployed Engineers (post-commitment embedded builders). GenAI FDE IV posts ask for production RAG, vector databases, cloud AI architecture, and customer discovery, and describe shipping agentic workflows, MCP servers, eval pipelines, and field feedback into the roadmap. Data Cloud FDE posts emphasize PySpark, SQL, BigQuery, and de-identification of PCI/PHI.

In May 2026 Thomas Kurian announced more FDE hiring inside a new AI-focused GTM organization. Channel Dive counted 59 related postings. The Information reported plans to hire hundreds. Google also committed $750 million to its partner ecosystem.

## AWS

On 30 June 2026 AWS announced a $1 billion FDE organization. Francessca Vasquez described an agentic-first model, compressed timelines, and customer self-sufficiency at the end of an engagement. Early named customers included the NFL, NBA, Allen Institute, Ricoh, Cox Automotive, and Southwest Airlines. A November 2026 update said AWS FDE had expanded to 15 countries. AWS also notes that earlier ML Solutions Lab work, from 2017, was a precursor. Sources: [AWS announcement](https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers), [CNBC](https://www.cnbc.com/2026/06/30/aws-amazon-ai-forward-deployed-engineers.html), [Reuters](https://www.reuters.com/business/retail-consumer/amazons-aws-commits-1-billion-toward-new-unit-embedded-ai-engineers-2026-06-30/).

Reuters reported pods of five to six engineers and 45-day periods. Confirm current engagement length on AWS pages before teaching it as policy.

## Microsoft

On 2 July 2026 Microsoft announced Microsoft Frontier Company, led by Rodrigo Kede Lima, with a $2.5 billion investment and 6,000 industry and engineering experts. Judson Althoff wrote that the effort “goes beyond what has been labeled as Forward Deployed Engineering.” Named customers included LSEG, Land O’Lakes, Unilever, and Novo Nordisk. Microsoft cited FDE partnerships with Accenture, Capgemini, EY, KPMG, and PwC. GeekWire noted that much of the 6,000 already worked at Microsoft and that the unit is not a separate legal entity. Sources: [Microsoft blog](https://blogs.microsoft.com/blog/2026/07/02/microsoft-frontier-company-ai-engineering-that-amplifies-and-protects-your-intelligence/), [CNBC](https://www.cnbc.com/2026/07/02/microsoft-commits-2point5-billion-6000-employees-ai-implementation-unit.html), [GeekWire](https://www.geekwire.com/2026/microsoft-announces-2-5b-frontier-company-to-embed-ai-engineers-inside-customers/).

## Data platforms

**Databricks** runs FDE and AI FDE teams inside professional services. Posts ask for production data/AI systems, customer embedding, reusable accelerators, and about 20% travel. A U.S. FDE post listed $139,000–$208,000. AI FDE posts emphasize RAG, agents, Text2SQL, evals, and production GenAI. Databricks also markets FDE as a customer offering. Sources: [Databricks FDE job](https://www.databricks.com/company/careers/engineering---pipeline/forward-deployed-engineer-8984921002), [Databricks FDE page](https://www.databricks.com/forward-deployed-engineering).

**Snowflake** Frontier Engineering FDE posts require LLM/RAG/agent experience, eval design, golden datasets, and at least 25% onsite time. Staff posts add pre-sale scoping, pushing back on unrealistic commitments, and productization plans. Pay bands on senior/staff posts run from the low $200Ks into the $300Ks and above at principal levels. Snowflake also lists FDE roles in India, Australia, and the Netherlands.

## Enterprise software and fintech

**Ramp** published one of the best first-party FDE operating essays: [Forward Deployed Engineering](https://engineering.ramp.com/post/forward-deployed-engineering), Leo Mehr, 5 August 2025. FDE started in fall 2023 to support the largest customers, grew from 2 to 16 engineers, and later built generalized enterprise features. Principles: always be scoping; generalize work; do more; we win when customers win. Hiring axes: drive, engineering fundamentals, customer empathy, communication. Many Ramp FDEs were former founders. Current Ramp posts include Forward Deployed Enterprise Product and AI Solutions, $189K–$330K plus equity, travel up to about 50% on the AI Solutions role. Ramp pairs FDEs with an AI Solutions Strategist, a modern Echo-like split.

**Stripe** created a Professional Services FDE team in 2026, then the listing closed; Privy, a Stripe company, still listed an FDE role. Stripe also posted Forward-Deployed AI Accelerator roles in sales strategy and marketing, showing title spread beyond engineering.

**Salesforce** senior FDE posts, as quoted by Orosz, list Agentforce implementation, data integration, debugging, and trusted-advisor work.

**Scale AI** hires public-sector FDSEs who embed with Army, Air Force, joint commands, and the intelligence community, often requiring TS/SCI, plus Frontier Agents Engineers for enterprise agent deployment.

## AI application companies

- **Glean**: Founding FDE, 0-to-1 product surfaces with C-suite customers, paired with Forward Deployed PMs, 25–50% travel, $160K–$270K on a 2026 post.
- **Harvey**: Forward Deployed Finance Engineer roles by vertical (buyout, real estate, private credit) in New York and London. Foundation Capital describes Harvey’s legal engineers sitting inside Am Law 100 firms to codify redlines and escalation.
- **Sierra**: uses **Agent Engineer** rather than FDE. Natalie Meurer told Latent Space the title should capture the technical work of building agents. Posts describe owning the agent development lifecycle with enterprises. Pay on some posts: $180K–$390K plus equity.
- **Cohere**: FDE, Agentic Platform; RAG, agents, evals, 20–40% travel.
- **Mistral**: FDE roles in Applied AI and cybersecurity deployments.
- **Cursor / Anysphere**: Latent Space interviewed Pauline Brunet on enterprise FDE and “software factory” deployments.
- **Cognition, Decagon, ElevenLabs, Replit, Perplexity, Rippling, Serval, Modal**: appear in a16z FDE Fellowship rosters or practitioner interviews. Modal’s Erik Bernhardsson discussed scaling FDEs without PMs.
- **LangChain, ElevenLabs, Decagon**: named by Leo Mehr as earlier-stage companies adopting FDE-like work.

Company-level hiring detail for data platforms, vertical AI, developer tools, and incumbent SaaS — including title variants, travel, stacks, and companies that currently do **not** use the FDE title — is in [12-enterprise-software-data-and-vertical-ai.md](12-enterprise-software-data-and-vertical-ai.md).

## Defense and dual-use

**Anduril** uses FDE and field-engineering titles for both software and hardware. Air Defense FDE posts require hardware/software/networking troubleshooting, tower climbing, up to 80% travel, and clearance eligibility. Strategic Defense FDSE posts involve Go/Rust/Python and Asia-Pacific travel. Production Technology FDEs embed on the factory floor and make ArsenalOS work at the program level, then promote patterns back to the platform. This is closer to classical field engineering than to Palantir’s software Delta, and a curriculum aimed at defense FDE must include hardware, logistics, and austere environments.

**Palantir government FDSE** and **Scale AI public sector** roles add clearance, classified or airgapped environments, and mission outcomes.

**Helsing, Shield AI, Vannevar, Saronic, Scale public sector, and other defense startups** hire field and deployment engineers; they do not always use the FDE title. Defense work adds clearance, austere environments, and contractor-accompanying-the-force rules. The longer defense survey is in [11-defense-government-and-dual-use.md](11-defense-government-and-dual-use.md).

## Consultancies and systems integrators

By 2026 the Big Four and global SIs had adopted the label:

- [Accenture Reinvention Deployed Engineering](https://www.accenture.com/en/services/cloud/application-transformation/reinvention-deployed-engineering)
- [Accenture Microsoft FDE practice](https://newsroom.accenture.com/news/2026/accenture-launches-microsoft-forward-deployed-engineering-practice-to-help-organizations-scale-ai-across-the-enterprise), 18 March 2026
- Accenture FDE job text: “This is not a consulting role.” The posting still sits inside a services firm, which is exactly the tension Gartner later named.
- [Deloitte Forward Deployed Engineering](https://www.deloitte.com/us/en/services/consulting/services/forward-deployed-engineering.html)
- [KPMG Senior Associate, Forward Deployed Engineer](https://www.kpmguscareers.com/jobdetail/?jobId=139512-B)
- PwC is described in secondary coverage as treating FDE as a delivery method and credential rather than only a title.
- McKinsey published an explainer, [What is a forward-deployed engineer?](https://www.mckinsey.com/featured-insights/mckinsey-explainers/what-is-a-forward-deployed-engineer), 16 October 2026, and is a partner in OpenAI’s Deployment Company.

ServiceNow and Accenture launched a joint FDE program in May 2026, per The New Stack.

## Internal FDEs

TechCrunch’s July 2026 reporting, citing Christian & Timbers, says enterprises in insurance, fintech, healthcare, and gaming are hiring FDEs internally so proprietary processes stay in-house. Chris Taylor of Ode said he was hearing the phrase “internal forward-deployed engineers.” A curriculum for enterprises should include this buyer-side role: the internal counterpart who can absorb a vendor FDE engagement and keep the system alive after exit.

## International hiring

FDE posts now appear in London, Paris, Munich, Berlin, Dublin, Tokyo, Seoul, Singapore, Sydney, Bangalore, Toronto, and Abu Dhabi. India listings include Veeam, CrewAI, Turing, Trail, and WizCommerce. Some India roles are night-shift support for U.S. customers, which is a different job from onsite embedding. UK coverage ties Palantir’s model to NHS and public-sector deployments. Korean and Swedish Wikipedia pages exist, which is a sign the title has left Silicon Valley jargon.

Local titles, visa and title-law constraints, India IT-services scale-up, Singapore’s 2027 shortage-occupation listing, and city-level hiring are in [17-international-and-non-us-perspectives.md](17-international-and-non-us-perspectives.md).

## NVIDIA, Meta, xAI / SpaceXSI

- **NVIDIA**: Senior FDE roles for open models and post-training, working through partners, with LoRA/PEFT, evals, and inference optimization. Pay on one Santa Clara post reached $187,500–$442,000.
- **Meta**: Forward Deployed Engineer, Enterprise AI, including Nashville and EMEA posts.
- **xAI / SpaceXSI**: FDE posts in San Francisco ($235K–$320K plus equity) and Western Europe. The work is production agents on Grok, evals, MCP, and leaving the customer able to run the system.

Role splits, DeepMind, GitHub, Apple internal FDE, AWS job-level travel and pay, and labs with no current FDE hiring are in [14-frontier-labs-and-big-tech.md](14-frontier-labs-and-big-tech.md).

## How employers differ on the product feedback loop

| Employer | What first-party sources emphasize |
| --- | --- |
| Palantir | Platform leverage; field work productized into Foundry |
| OpenAI | Eval-driven feedback to Product and Research; make the next deployment easier |
| Anthropic | Codify repeatable patterns; partner and academy scale |
| Ramp | Generalize customer work into product; avoid the “octopus” of one-off tentacles |
| Databricks | Billable delivery plus accelerators and roadmap feedback |
| AWS | Customer self-sufficiency, runbooks, knowledge graphs |
| Gartner’s warning | Through 2028, less than 20% of FDE engagements will turn recurring needs into core product |

Orosz’s November 2026 update to his 2025 essay is important for curriculum design: in practice, he writes, most FDEs at most companies do **not** contribute back to platforms, and many 2026 roles look like an “AI-pilled solutions architect + product engineer combo.” Teach the ideal loop, then teach students to read a job post for whether the loop actually exists.
