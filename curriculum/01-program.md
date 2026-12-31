# Program design

This file is the architecture of the flagship: duration, learner paths, pedagogy, the content inventory, the 36-week spine, the six-week feeder, and later specialization courses. Delivery is in [`02-delivery.md`](02-delivery.md). The finance problem’s required FDE steps are in [`06-company-problem.md`](06-company-problem.md). Week-level teaching is in [`03-syllabus.md`](03-syllabus.md). Assessment is in [`04-assessment.md`](04-assessment.md).

## Program shape

The flagship is a **36-week professional program** for working engineers, about **12 to 15 hours a week**, roughly **450 to 540 hours**. A full-time cohort can compress the same sequence into 24 weeks. A 6-month studio can work if the studio is dense. It is too short if the calendar is lectures plus one simulated client. Duration without studio density is theater.

Five-week intensives can teach the shape of an engagement. Six-month institute certificates can teach a production AI stack. Neither is long enough to practise discovery, access, evals, security review, adoption, handover, and a full defense of one finance engagement. [Anthropic Frontier Academy](https://claude.com/programs/frontier-academy) describes a medical-model residency: a 4-day intensive, then 12 weeks at the engineer’s own organization. The flagship copies that pedagogy. It does not copy Anthropic’s product or credential.

| Block | Weeks | Hours | Purpose |
| --- | --- | --- | --- |
| Phase 0. Orientation and diagnostic | 1 | About 12 | Route the learner. Set the standard. |
| Phase 1. Foundations | 2–6 | About 60 to 75 | Role, production craft, first customer conversation |
| Phase 2. Field craft | 7–12 | About 75 to 90 | Discovery, data, identity, integration, scoping |
| Phase 3. Production AI | 13–19 | About 90 to 105 | Retrieval, agents, evals, cost, guardrails |
| Phase 4. Enterprise delivery | 20–25 | About 75 to 90 | Deploy, secure, operate, adopt, hand over, distill |
| Phase 5. Studio | 26–32 | About 90 to 105 | Continue the same finance engagement under studio pressure |
| Phase 6. Capstone and defense | 33–36 | About 50 to 60 | Finish, hand over, and defend that same engagement |

Do not compress the flagship into five or six weeks and still call it the flagship. A 6-week intensive can be a feeder.

Judgment, ethics, and buyer literacy run through the core. Week 1 sets the product-loop and buyer-exit test. Week 2 grades numbers and postings. Week 6 grades the NHS FDP pack. Week 21 redlines AWS versus Infor. Week 23 writes the customer-selection memo. Defense depth and full buyer-side practice stay in T6 and T12.

## Learner paths

Every learner takes the same core. Routing happens at the diagnostic.

| Path | Who | Extra work |
| --- | --- | --- |
| Core | Working software engineers with production experience | None beyond the core |
| Bridge | Engineers who can code but have never shipped a service | Extra Phase 1 labs on APIs, tests, containers, SQL |
| Switcher | Solutions engineers, consultants, PMs who already talk to customers | Extra production-craft labs; they may test out of some communication drills |
| Builder-weak-on-agents | Strong engineers with little LLM production work | Compress Docker and CI refreshers. Spend the extra time on traces, evals, retrieval, agent identity, and coding-agent review. Agents tangent may run in parallel from Phase 3. |
| Agent-strong-weak-on-field | People who can build agents and cannot run a customer meeting | Extra discovery and stakeholder studios |
| Model-fluent, cannot ship | People who can prompt and demo a notebook RAG | Extra production software, SQL, identity, deploy, and on-call. Start them on bounded agents, not multi-agent frameworks or fine-tuning. |

Tangents are electives after the diagnostic. A learner who is weak on agents still completes the core agent modules. The tangent adds depth.

Honest market tracks, separate from the pedagogy paths above:

| Track | Who | What the 2026 market actually supports |
| --- | --- | --- |
| Foundations | New grads or career switchers who already pass the SWE diagnostic | [Palantir FDSE new grad](https://jobs.lever.co/palantir/66b495eb-aaf9-4bf9-a759-41854534add7), C3.ai new grad, possibly early-career deployed-engineer seats |
| Builder conversion | Three-to-five-year SWEs or data engineers | AWS, Snowflake, Salesforce builder seats, Scale, Ramp, Hippocratic, Cohere application FDE |
| Senior / specialist | Five-to-eight-plus years with customer delivery | OpenAI, Anthropic, Google, SpaceXSI, [Glean](https://job-boards.greenhouse.io/gleanwork/jobs/4651990005); public sector only if clearance-eligible |

Prerequisites, required as evidence: production coding in Python plus one of TypeScript, Java, or Go; data structures and unfamiliar-codebase work; SQL; HTTP and auth; Linux, Git, basic cloud; written English a customer engineer and a non-technical manager can both follow. If a candidate cannot pass a Palantir-style coding screen, they are a software-engineering candidate first.

Spend course hours on discovery, enterprise integration, applied LLM systems, evals, security, handover, productization, and customer communication under pressure.

## Pedagogy

The job is learned by doing engagements. The course is built so the learner can read the curriculum, watch it being taught, and do it themselves.

- **Book.** The written curriculum, read after login.
- **Video course.** The whole process taught on video, including role-play of the FDE and the company.
- **Interactive simulation.** The learner enters a company of agents as the FDE and works the story from beginning to end. This is the key practice. Delivery detail: [`02-delivery.md`](02-delivery.md).
- **Studio.** Each phase ends in a build or a customer artifact. [IIT Delhi](https://cepqip.iitd.ac.in/post/program/advanced-certificate-in-ai-forward-deployed-engineering-batch-2)’s five portfolio builds are the right instinct. The flagship adds access politics, evals, handover, and a live defense.
- **Medical-residency model.** Learn from practitioners, practise on cases, then practise under supervision. Miller’s ladder is the assessment map: knows, knows how, shows how, does ([Miller, 1990](https://doi.org/10.1097/00001888-199009000-00045); [Europe PMC record](https://europepmc.org/article/MED/2400509)). The book and the video carry knows and knows how. The simulation carries shows how.
- **Standardized-customer practicals.** Short OSCE-style stations: discovery, security review, executive demo, incident. Two assessors. Immediate feedback. These measure simulated competence. They do not replace a defended deployment. Station format: [Harden et al., 1975](https://www.bmj.com/content/1/5955/447); [Hijazi and Downing, 2008](https://pmc.ncbi.nlm.nih.gov/articles/PMC6074425/).
- **Cognitive apprenticeship.** The video and a practitioner model a discovery call or a debug. Learners do the next one in the simulation, with coaching. Scaffolds fade. Learners write the decision down. Source: [Collins, Brown, and Newman](https://doi.org/10.5840/thinking19888129); [AFT 1991 summary](https://www.aft.org/ae/winter1991/collins_brown_holum).
- **Case method.** Incomplete information, competing stakeholders, and a decision. Useful for discovery. Shipping remains the assessed object.
- **Live defense.** A panel that can fail the learner. Architecture, economics, security, adoption, and exit. Change a requirement mid-defense.
- **Critique.** Learners grade vendor case studies and job posts.

Simulated customers must include contradiction. [LearnFDE](https://learnfde.dev/curriculum.html) hides requirements in stakeholder quotes and plants a conflict. That is the right design. A brief that can be solved by reading the first paragraph is not FDE training.

Every project is labeled: fictional, simulated with agents, simulated with actors, internal customer, or external customer. A learning project is never presented as client work. [Codebasics](https://codebasics.io/live-bootcamp/fde-bootcamp-ai-engineers-cohort) already labels fictional companies in its FAQ and then blurs that in marketing. The flagship keeps the label.

Live customer work is preferred when a real organization can sponsor a scoped, low-risk engagement with data rules. [Taylor University Software Studio](https://dl.acm.org/doi/10.1145/1953163.1953209) is the published analogue: students build production-quality software that real external customers deploy and use, typically with nonprofits. The paper says those projects are not “bet the business” work; they are often “nice to have” features. The flagship keeps that project-selection rule. Remaining live-customer safety rules are a design choice: a named owner; no SLA the school cannot keep; a senior reviewer before anything reaches the customer. If a live customer cannot be staffed honestly, run a partner-graded simulated deployment and say so.

Cohorts stay small enough to coach. Design choice: 16 to 24 learners. A 200-person batch cannot run standardized-customer stations or a studio. [IIT Kharagpur’s public page](https://www.futurense.com/iit-kharagpur/executive-pg-certification-in-forward-deployed-ai) printed batch size 200. Operating detail is in [`05-operations.md`](05-operations.md).

## Weekly rhythm

A typical week follows the three parts:

1. **Read** the book chapter for that week.
2. **Watch** the matching video unit, including any role-play of the FDE and the company.
3. **Do** the lab, and enter the simulation when the week has customer work: interview, access request, demo, security review, or handover.
4. Submit the artifact: a brief, a trace, an eval result, a stakeholder note, or a decision record.

A live studio or seminar of two to three hours still exists for coaching. The simulation is the doing, including outside that hour.

Office hours exist for debugging and for rehearsal of customer conversations. Rehearsal is part of the work. Vaughan’s handbook appendix lists the conversations that matter: the sponsor with a solution, the expert who skips the workaround, the data owner who will not engage, the security review, the late request, the reluctant receiving team. Handbook: [Leanpub](https://leanpub.com/fde-handbook).

## Staffing

A premium program needs three kinds of instructor:

1. A practising or recently practising FDE who can run a customer studio
2. A production engineer who can fail a weak system
3. A reviewer for security, evaluation, and evidence quality

Guest practitioners beat celebrity lectures. Use primary voices as readings and, where possible, as critics of student work.

## What the certificate means

Publish two tiers. **Defended** means the learner passed the gates, the studio, the capstone, the handover test, and the live defense. **Participated** means attendance without that standard. [IIT Delhi](https://cepqip.iitd.ac.in/post/program/advanced-certificate-in-ai-forward-deployed-engineering-batch-2) prints a 50 percent marks and 50 percent attendance bar. [Masai / IIT Roorkee](https://www.masaischool.com/program/iit-roorkee/fde) prints 65 percent attendance and at least 30 percent overall score. A program that cannot fail people will be treated as theater.

The certificate is not a government licence. [CSIA’s draft](https://www.csia.org.cn/files/2026/12/571971c6f9ea40fba1aa278710b01ed3.pdf) says a capability certificate does not replace legally required occupational qualifications. [Japan FDE Association](https://japan-fde.org/certification) prints 国家資格ではありません. China, Japan, AWS, Anthropic, Tencent, Huawei, Alibaba, and vendor councils sell different objects under similar names. Unlike grade scales stay unmerged. The flagship says that in the first week.

## Pricing implication

This plan does not set a price. It does set the product. A flagship that costs more than [O’Reilly’s five-week intensive](https://www.oreilly.com/live/intensive-forward-deployed-engineering.html) or [Maven’s six-week agent bootcamp](https://maven.com/boring-bot/ai-system-design) has to include the studio, the defense, critique of evidence, and instructor time on customer rehearsal. If those are missing, the program is a content library.

## Relationship to later courses

The flagship is the trunk. Tangents are separate courses, sold later. A learner may take a tangent during Phase 3 or after graduation. An optional residency can follow graduation: twelve months, with a mentor, including a second live or high-fidelity engagement and a second defense. That residency is how the program approaches Anthropic’s medical model. It is not required for the flagship certificate. A course can teach the craft. It cannot replace a company’s own role definition, mentors, and a product team that absorbs field work.

## Week map

Each week is a step on the same finance problem. Each week has a book chapter, a video unit, and, where the week has customer work, simulation work. Detail is in [`06-company-problem.md`](06-company-problem.md), [`03-syllabus.md`](03-syllabus.md), and [`02-delivery.md`](02-delivery.md).

| Week | Phase | Focus | Read / watch / do | Main artifact |
| --- | --- | --- | --- | --- |
| 1 | 0 | Role test, three-posting classification, diagnostic, routing | Book ch. 1; video orientation; short CEO interview | Role brief, posting classification, learning contract |
| 2 | 1 | The job in practice; grade a number; classify three postings | Book; video of an FDE week; posting and case work | Case-study grade and posting read |
| 3 | 1 | Production service habits | Book; video debug; inherited-service lab | Shippable inherited service |
| 4 | 1 | Enterprise APIs, webhooks, idempotency | Book; video of API failure; integration lab | Integration lab |
| 5 | 1 | First discovery conversation | Book; video discovery role-play; simulation interview | Recap and question list |
| 6 | 1 | Mini-capstone; NHS FDP claim grade | Book; video evidence grading; mini-capstone | Repo, demo, one-pager, claim grade |
| 7 | 2 | Discover the work and the exceptions | Book; video shadowing; operator interviews | Current-state workflow map |
| 8 | 2 | Tacit knowledge, data-owner politics, a simulated “no”, week-one infrastructure request | Book; video of a no; data-owner interview | Access plan, alternative extract, request list |
| 9 | 2 | Hostile data, ETL, reconciliation | Book; video reconciliation; data lab | Data-readiness note |
| 10 | 2 | Systems, identity, integration design | Book; video with the CTO agent’s seat; design lab | Integration and identity design |
| 11 | 2 | Qualify, scope, write the brief | Book; video scoping; simulation scope meeting | Brief and SOW |
| 12 | 2 | Field-craft capstone | Book; video refuse-or-proceed; simulation decision | Discovery-to-scope pack |
| 13 | 3 | Models, context, adaptation decision | Book; video adaptation; memo | Adaptation memo |
| 14 | 3 | Permission-aware retrieval | Book; video retrieval; RAG lab | RAG plus retrieval eval |
| 15 | 3 | Tools, workflows, bounded agents | Book; video guarded agent; agent lab | Guarded agent |
| 16 | 3 | MCP and act-as-user identity | Book; video MCP; MCP lab | MCP server |
| 17 | 3 | Evals as specification | Book; video eval gate; harness lab | Eval harness and release gate |
| 18 | 3 | Guardrails, cost, traces | Book; video traces; harden lab | Hardened service |
| 19 | 3 | Production-AI mini-capstone | Book; video defended slice; capstone | Defended AI slice |
| 20 | 4 | Deploy into a constrained environment | Book; video deploy; deployment lab | Deployment package |
| 21 | 4 | Security review, governance, and contract redline | Book; video security role-play; security-agent interview | Security note and IP redline |
| 22 | 4 | Shadow mode, Day-2 ownership, and ship decision | Book; video shadow and Day-2; ship lab | Ship decision plus Day-2 operations note |
| 23 | 4 | Adoption, change, ethics refusal, customer selection | Book; video refusal; HR and operator interviews | Training plan, ethics decision, selection memo |
| 24 | 4 | Handover and autonomy | Book; video handover; receiving-owner simulation | Runbook; another learner operates it |
| 25 | 4 | Distill, second-use-case test, economics, executive readout | Book; video readout; CEO readout in simulation | Field note and readout |
| 26 | 5 | Studio: re-qualify and rediscover under pressure | Book; video studio; same finance company | Studio brief |
| 27 | 5 | Studio: access and data | Book; video access fight; data-owner and CTO interviews | Studio data pack |
| 28 | 5 | Studio: slice and eval | Book; video slice; build against company data | Golden set v1 |
| 29 | 5 | Studio: integrate and harden | Book; video integration; CTO and security | Pre-review system |
| 30 | 5 | Studio: shadow and revise | Book; video shock; mid-story shock fires | Locked acceptance evidence |
| 31 | 5 | Studio: adopt, hand over, and run Day-2 | Book; video handover; receiving owner | Cold handover and Day-2 note |
| 32 | 5 | Studio: distill and review | Book; video distill; readout to CEO | Studio defense |
| 33 | 6 | Finish discovery gaps and lock scope on the same problem | Book; video; same finance company | Locked brief |
| 34 | 6 | Finish build and eval on the same problem | Book; video build; same company | Midpoint demo |
| 35 | 6 | Harden, hand over, distill the same engagement | Book; video handover; receiving owner | Full artifact pack |
| 36 | 6 | Live defense and hiring pack | Book; video defense specimen; live panel | Defense and portfolio |

**Start.** Define the job. Test the learner. Teach production habits and the first customer conversation.

**Early middle.** Discovery, data, identity, integration, scoping.

**Middle.** Production AI: retrieval, bounded agents, MCP, evals, cost, guardrails. Always with the option to use less AI.

**Late middle.** Deploy, secure, shadow, run Day-2, adopt, refuse a harmful ask, hand over, distill, present.

**End.** Finish the same finance engagement, hand it over, and defend it.

A graduate leaves with a defended finance deployment, a portfolio of field artifacts, and the ability to survive decomposition, foreign-system, customer, eval, and handover exercises. Healthcare is the next vertical, with a new company and a new problem.

## Must-include inventory

The inventory is synthesized from the research corpus, live 2026 syllabi, book tables of contents, employer writing, and draft competency standards. Recurring modules in weaker courses are included only when the job actually requires them.

### 1. The field, the title, and the adjacent jobs

- Function versus title. Teach the four-part test.
- Origins, taught as a range. [Science 2009](https://www.science.org/doi/10.1126/science.325_409) and the 2010 court answers are stronger than later founder lore. Teach a range of founding dates.
- Historical ancestors: IBM customer engineers and systems engineers, CICS and HASP field origins, semiconductor FAEs, NVIDIA DevTech, premium support embeds, Japanese 客先常駐, Indian onsite delivery. Embedding is older than the title. Palantir’s distinctive claim is the productization loop.
- Palantir Dev versus Delta, and Echo / Deployment Strategist. Many 2026 startups have no Echo, so their FDEs do both jobs.
- Five-plus operating models: platform Delta; lab FDE plus a deployment subsidiary; hyperscaler deployment org; data-platform and SaaS FDE; application FDE under another title; consultancy FDE.
- Four jobs under one title: builder, adoption, domain, services.
- CSIA’s three role types as a cross-check: business-type, technical-type, and product-type. The flagship still requires production software. Dual entry is a routing fact.
- Business results, not feature go-live, as the delivery test. CSIA prints that definition. Zhejiang grades effect, efficiency, use, and compliance.
- Adjacent roles: solutions engineer, solutions architect, customer engineer, applied AI engineer, implementation consultant, internal FDE.
- How to read a posting: code ownership, customer-site work, org placement, travel, pay, year bar, and whether field learning can reach the product.
- Three posting filters, applied before keyword counts: does the seat require production code in the customer environment; who owns the work after go-live; does field work change the product. Quota or commission language is a sales signal even when the title says FDE. Hand-off after the sale is solutions engineering. Remaining after go-live to debug production is closer to FDE.
- Title collisions. The same letters also cover pre-sales deployed engineers, billable professional-services FDEs, internal factory or infrastructure FDEs, and inference-infra seats. [Bloomberry’s 60/30/10](https://bloomberry.com/blog/i-analyzed-1000-forward-deployed-engineer-jobs-what-i-learned/) builder / sales-rebrand / internal split is an author’s classification of a January 2026 sample.
- Demand counts that treat the title as one occupation inflate the market. Consulting-firm posting volume is ads, not hires.
- Title inflation and FDE-washing. Teach students to test the work. Distinguish title arbitrage from renaming work that did not change. Apply the product-loop, outcome-ownership, and buyer-exit test. Sources: [Gartner washing note](https://www.gartner.com/en/documents/8113897), [IDC](https://www.idc.com/resource-center/definitions/what-is-forward-deployed-engineering/), [Mabrey](https://tedmabrey.substack.com/p/sorry-that-isnt-an-fde), [Orosz](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers), [Sutter](https://rlsutter.substack.com/p/the-fde-role-doesnt-scale-the-label), [Sankar](https://www.piratewires.com/p/primacy-of-winning-shyam-sankar-palantir), [a16z titles](https://a16z.com/forward-deployed-job-titles/), [Forrester](https://www.forrester.com/blogs/forward-deployed-engineers-are-the-training-wheels-for-ai-reinvention/). Label company rhetoric and analyst summaries as such.
- Year-bar honesty. Palantir and C3.ai still publish new-grad FDE seats. OpenAI, Google Cloud FDE III, [Databricks](https://www.databricks.com/company/careers/engineering---pipeline/forward-deployed-engineer-8984921002), [Scale Public Sector](https://scale.com/careers/4481921005), and SpaceXSI cluster at about five years plus customer-facing production work. A course cannot manufacture that bar.
- What builder posts rarely require: a vendor FDE certificate, training a frontier model from scratch, or classic ML frameworks as the core.
- Palantir’s experienced FDSE posts still lead with data, custom apps, and customer embedding. AI appears more in duties than as a hard candidate requirement. Teach that range.

### 2. Production software craft

- Production Python, and enough TypeScript to work in customer web systems. Other languages appear in defense and platform posts; teach transfer.
- Working inside systems the learner did not write.
- APIs, auth, pagination, rate limits, retries, idempotency, webhooks.
- Testing, Git, code review, containers, CI/CD, secrets, structured logs.
- Debugging under customer constraints: no admin rights, incomplete docs, hostile exports.
- Coding agents as a force multiplier, with review, blast radius, and the risk of glue-code atrophy.

This is the bar Ramp treats as a pass. Drive, empathy, and communication sit on top of it.

### 3. Data access, integration, and the politics of information

- Data integration as the unglamorous core: gain access, clean, and put the data where the work can use it.
- Data-owner politics. [Qureshi](https://nabeelqu.co/reflections-on-palantir) and [Constantin](https://sarahconstantin.substack.com/p/the-great-data-integration-schlep) are assigned readings. Some 8–12 week pilots were consumed by access fights. Teach the “no”: DBA refusal, legal hold, snapshot versus live, who may approve a replica, and how the eval set changes when production access does not arrive.
- Messy sources: PDFs, scans, spreadsheets, undocumented tables, disagreeing exports.
- Legacy contracts the customer still runs: SOAP, XML, file drops, and systems with no API.
- Inheriting undocumented customer code. Map it, write characterization tests, and leave the rewrite for later.
- ETL that skips and reports bad rows rather than crashing or silently dropping them.
- SQL, lineage, data contracts, and reconciliation.
- Identity, permissions, row-level access, audit trails.
- De-identification of PCI and PHI where the engagement requires it.
- Ontology and semantic modeling as a way to make enterprise objects usable. Teach the idea. Teach vendor ontology products as specimens.

### 4. Applied AI systems

- Model properties that change the build: non-determinism, context limits, cost, latency, fluent failure.
- Prompting, structured outputs, context engineering, and model choice on evidence.
- The decision: do not use AI; use deterministic code; use retrieval; use a workflow; use an agent; fine-tune only when the evidence says so.
- RAG on messy enterprise documents: ingestion, chunking, hybrid search, reranking, citations, abstention, permission-filtered retrieval, freshness. Eval cases include permission-denied and unanswerable questions.
- Tools, agent loops, harnesses, skills, MCP, and when to stop short of an agent.
- Multi-agent systems only when they earn their cost.
- Human review, shadow mode, and progressive autonomy.
- Durable HITL workflows that can wait, recover, and avoid repeating a side effect.
- Human–AI duty split: classify each action as automatic, human-confirmed, or human-decided. CSIA D1.3 is the public specimen.
- Cost, latency, caching, routing, and unit economics. Measure cost per completed task.
- The production infrastructure that is usually missing at kickoff: access, snapshots, tool gateway, matching eval and production runtime, transcripts, harness, CI gates.
- Skills as procedure, MCP as access. Start with one agent loop. Add sub-agents only when evals justify it.
- Voice and document vision as deployment surfaces, at core-literacy level. Deep voice work is a tangent.

[IIT Hyderabad](https://www.ailaunchpad.cse.iith.ac.in/programs/fde-practitioner/) and [Hamza Farooq’s Maven bootcamp](https://maven.com/boring-bot/ai-system-design) go deep on harnesses, GraphRAG, and multi-agent systems. That depth belongs in the agents tangent. The core must still make a learner able to ship a bounded agent and honest enough not to overbuild.

### 5. Evaluation as specification

- Evals as the spec. Ghanemzadeh’s chapter title is right even if the book repeats the MIT 95% claim. Book: [author page](https://ghanemzadeh.com/books/forward-deployed-ai-engineering/); [Amazon TOC](https://www.amazon.com/Forward-Deployed-Engineering-Enterprise-Production/dp/1809310164).
- Golden sets from production-shaped data.
- Eval sets that match live distribution. Leakage and overfitting are fail conditions. CSIA D2.2 is the public specimen.
- Binary or rubric grading, error analysis, held-out sets, regression gates.
- Trajectory evals for agents: tool choice, stop conditions, forbidden actions.
- LLM-as-judge, with calibration against subject-matter experts.
- Customer-agreed acceptance criteria before the build. [Anthropic’s playbook](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) is the clearest public specimen: accuracy, critical errors, human checkpoints, entitlements, interaction, business metrics.
- Production traces feeding the eval set.
- The customer owns the eval suite after handover.

Hamel Husain’s December 2026 remark that evals are the most important *technical* skill for FDEs matches what lab and data-cloud posts now ask. Palantir new-grad posts reviewed in the corpus do not name evals. Teach the skill anyway. The 2026 AI-FDE job requires it. Method: [Husain](https://hamel.dev/blog/posts/evals/); [Husain and Shankar FAQ](https://hamel.dev/blog/posts/evals-faq/).

### 6. Discovery, scoping, and commercial judgment

- Stated problem versus real problem. Watch operators. Collect the customer’s nouns and verbs.
- Stakeholder maps: sponsor, operator, data owner, security, finance, blocker.
- [The Mom Test](https://www.momtestbook.com), [Interviewing Users](https://rosenfeldmedia.com/books/interviewing-users-second-edition/), and [GDS observation](https://www.gov.uk/service-manual/user-research) as method.
- Discovery anti-patterns: sponsor-only interviews, future-opinion questions, taking the request as the problem.
- Always be scoping. Ramp’s rule. Question every requirement. Practise saying no.
- SOW or one-page brief: problem, user, baseline, slice, non-goals, decision rights, data access, success test, exit criteria, owner.
- RAID log: risks, assumptions, issues, dependencies.
- Productization Decision Record and requirement-drift log. [Bhatnagar, IEEE RE 2026](https://doi.org/10.1109/RE68928.2026.00035) names these artifacts. The author says the framework is not empirically validated. Use the artifacts.
- Agent Requirement Document or equivalent, started on day one of discovery.
- Build nothing as a legitimate decision. Gayle’s early-release chapter is explicit: agent, worker, or no software at all. [Author page](https://padengayle.com/book).
- Value case, baseline metrics, and identified versus realized savings.
- Pricing literacy: subscription-bundled, professional services, outcome, sprint. [ICONIQ](https://www.iconiq.com/growth/reports/the-fde-advantage-turning-deployment-into-compounding-value) found all of these. Teach the questions.
- When to walk away.

### 7. Enterprise delivery, security, and regulated work

- Deployment topologies: vendor cloud, customer VPC, private link, on-prem, air gap.
- Named identity, least privilege, secrets, audit logs, customer devices and jump hosts.
- Security review as a parallel workstream from day one.
- Prompt injection, tool abuse, PII leakage, tenant isolation. Defensive design only. [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/).
- Governance records: purpose, data sources, eval results, owner, human review, retirement.
- Sector overlays at literacy level: [HIPAA 45 CFR 164.312](https://www.ecfr.gov/current/title-45/section-164.312), PCI, [GDPR](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679), [India DPDP Act 2023](https://www.meity.gov.in/static/uploads/2024/02/Digital-Personal-Data-Protection-Act-2023.pdf), SOC 2, and for public sector FedRAMP / IL literacy. Defense depth is a tangent. [NIST SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) is the control-catalogue literacy source.
- Incident response, rollback, and customer-facing status writing.
- Production ownership after go-live: named owner, on-call, rollback trigger, sampled QA, drift and cost alerts, and SOP change that forces an agent or eval change. Anthropic’s public playbook ends at sustain.
- Contract questions: IP, knowledge transfer, exit, data residency. [AWS FDE Terms](https://aws.amazon.com/legal/fde_terms/) and [Infor FDE Terms](https://dam.infor.com/api/public/content/b5c5c4d63ebe413e8b74ff649414edfa?v=de9ed090) take opposite IP positions. Teach students to read the contract.
- The contract questions a graduate must be able to answer: who owns field-built code, prompts, eval sets, connectors, workflows, and runbooks; whether knowledge transfer is a deliverable with its own acceptance test; the exit date if internal teams are not ready; whether the customer can modify the system without the vendor; where prompts, logs, embeddings, and support access reside; whose laptop or jump host holds customer data; which audit logs exist for vendor access; who the internal owner is after week one; whether the internal team can extend the system six months after handoff without a change order.
- U.S. copyright default, taught as literacy: a vendor FDE is ordinarily the vendor’s employee, so field-built software is usually vendor-owned unless the contract assigns it. Calling the work “work for hire” in conversation does not make commissioned software a work made for hire. [17 U.S.C. 101](https://uscode.house.gov/us/usc/t17/s101/); [17 U.S.C. 201](https://uscode.house.gov/us/usc/t17/s201/).

### 8. Adoption, communication, and handover

- Demo craft without demo theatre. Their data. A fallback. Honest mock-versus-real.
- Executive readout tied to a business metric.
- Bad news early, with a plan.
- Training operators. Change management. Overriding the system is expected.
- Adoption artifacts: named working team, SOP with human takeover, usage dashboard, reinforcement after go-live.
- The autonomy ladder: observer, co-builder, operator.
- Runbooks, admin surfaces, eval ownership, named internal owner.
- Hypercare after handover. Demo day is one milestone in the engagement.
- Acceptance on operational evidence: effect, efficiency, use, compliance.
- The six-month test: can the internal team extend the system without a change order?
- Consulting courses that stop at the recommendation, the demo, or go-live are incomplete. Borrow problem definition and executive writing. Capstones must include a working system and a handover.

### 9. Productization and field feedback

- Gravel road to paved highway. [McGrew’s metaphor](https://www.ycombinator.com/library/Mt-the-fde-playbook-for-ai-startups-with-bob-mcgrew).
- Always be scoping versus generalize. Ramp names the tension. Taste is the skill.
- Field notes that propose a reusable pattern. [Som Nath’s Friday rule](https://som.fyi/blog/forward-deployed): if the fold-back does not happen, the week was consulting.
- Distinguishing configuration, connector, and platform capability.
- Why the loop often fails. [Orosz](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers) and [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-09-29-gartner-predicts-70-percent-of-enterprises-will-abandon-agentic-ai-built-by-vendor-forward-deployed-engineering-by-2028) both say field learning rarely becomes core product. Teach the failure, and the Palantir success story.
- Knowledge compounding: [PostHog’s shared FDE notes](https://posthog.com/blog/what-fde-teams-get-wrong) are a specimen of Distill.

### 10. Judgment, ethics, evidence, and career

- Facts, assumptions, unknowns. Decision records. Premortems.
- Critiques: consulting rebrand, buyer dependency, travel, burnout, representation.
- Grade a number before teaching it. [Gartner’s 29 September 2026](https://www.gartner.com/en/newsroom/press-releases/2026-09-29-gartner-predicts-70-percent-of-enterprises-will-abandon-agentic-ai-built-by-vendor-forward-deployed-engineering-by-2028) 70% abandonment and less-than-20% productization figures are forecasts. The 70% figure is about abandoning vendor-built agentic systems. The underlying research note was not retrieved. [Channel Dive](https://www.channeldive.com/news/anthropic-aws-forward-deployed-engineer-certifications/832157/) figures on fees and headcount are secondary and were not in the press release.
- Buyer independence as the success test. Gartner’s buyer model: before signing, during delivery, exit.
- NHS Federated Data Platform as a case-study grading exercise. Open [NHS England case studies](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/impact/case-studies/), [FAQ](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/fdp-faqs/), [privacy notice](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/security-privacy/nhs-fdp-privacy-notice/), [NDG access response](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/security-privacy/response-to-the-national-data-guardians-request/), [NDG statement](https://www.gov.uk/government/news/national-data-guardian-statement-on-nhs-federated-data-platform-data-access-in-response-to-the-not-with-my-nhs-data-campaign), [OSR](https://osr.statisticsauthority.gov.uk/news/nhs-england-federated-data-platform-fdp-presentation-and-communication-of-information-and-performance-metrics/), [Health Foundation](https://www.health.org.uk/sites/default/files/2026-07/Results%20from%20a%20descriptive%20analysis%20of%20the%20relationship%20between%20adoption%20of%20OPTICA%20and%20delayed%20discharge%20from%20hospital.pdf), [Foxglove](https://www.foxglove.org.uk/2026/06/17/nhs-england-palantir-delivering-benefit-nhs/), [NAO](https://www.nao.org.uk/reports/digital-patient-records-and-nhs-productivity/), and the [contract explainer](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/security-privacy/contract-explainer/). No NHS England page titled “access statement” was found. Separate identified versus realized savings, before/after versus causal, module names, uptake versus benefit, and lock-in versus continuity of care. Official records usually say “Palantir engineers” or “supplier staff.”
- MIT NANDA 95%: teach the deployment gap. The [PDF](https://assets-eu-01.kc-usercontent.com/7ff82934-dc53-0199-2df4-63cc0bc840bc/1c9155fa-b0bf-4d3b-b3d6-edaf626f3f78/v0.1_State_of_AI_in_Business_2025_Report.pdf) is labeled preliminary. [Fortune’s later paraphrase](https://fortune.com/2025/08/18/mit-report-95-percent-generative-ai-pilots-at-companies-failing-cfo/) does not match the published sample sizes. If 20% piloted and 5% succeeded, that is not “95% of pilots failed.” See also [NewMR](https://newmr.org/blog/myth-number-2-mit-showed-that-95-of-ai-pilots-fail/).
- Ethical customer selection and contested customers. Students write a customer-selection memo that can say no. Separate vendor policy, advocacy, and government or customer use.
- Occupational ethics as graded cases: data sovereignty, honest bad news, lock-in, displaced-worker harm, refusal of a harmful ask, and representation of what the technology can do. [Fan Bing’s afterword](https://github.com/xdash/FDE-the-Guidance-Book-of-Forward-Deployed-Engineer) is a public specimen of this list. Use it as a starting rubric. The GitHub edition is free to read and restricts commercial reuse.
- Evidence grading as a craft distinct from evals: separate demo anecdote, offline eval, shadow-mode grade, production metric, and causal claim. Require the denominator, the window, and the judge. Require a failed case in the portfolio.
- Failed engagements as teaching objects. A postmortem of a live-but-unused or refused deployment is part of the craft.
- Labor literacy: travel, clearance, pay-series disagreement, reading an offer. Separate posted base, self-reported total compensation, modeled estimates, visa wage filings, and official occupation wages. Teach [Levels.fyi](https://www.levels.fyi/t/software-engineer/title/forward-deployed-engineer)’s dated headline and its internal inconsistency. On 31 December 2026 the page printed median U.S. FDE total compensation $230,000; percentile cells were login-masked on one pass. LinkedIn’s 18% figure is a 2025 U.S. hire share for women, not a share of all FDE workers ([LinkedIn AI Talent Divide](https://delivery-p143253-e1476319.adobeaemcloud.com/adobe/assets/urn:aaid:aem:81d35729-ba25-4ecd-9365-146d22005a2b/original/as/The_AI_Talent_Divide_2026.pdf)). No published FDE burnout or attrition rate was found. [FDE Council travel snapshot](https://www.fdecouncil.com/research/in-house-vs-consultant-fde/): 434 consultant/vendor postings and 15 in-house postings; travel is 65% of 424 consultant postings with full text, and 0 of 7 in-house postings with full text. Do not read 434:15 as a market ratio.
- International title and onsite-rebrand literacy: [Canada’s engineer-title rules](https://engineerscanada.ca/become-an-engineer/use-of-professional-title-and-designations); [Singapore’s 2027 shortage-occupation listing](https://www.mom.gov.sg/-/media/mom/documents/work-passes-and-permits/compass/sol-guidebook-upcoming.pdf) as an immigration signal. Prefer that guidebook over the [SOL HTML page](https://www.mom.gov.sg/passes-and-permits/employment-pass/eligibility/compass-c5-skills-bonus-shortage-occupation-list-sol), which still showed the November 2025 list on earlier reads and did not name FDE; Japan, China, and Korea critiques of 客先常駐, 驻场, and SI resident-staff rebrands.
- Interview loops: decomposition, learning an unfamiliar system, customer simulation, ownership. Most job posts do not describe the loop. Teach official hiring pages. Treat third-party round names as candidate reports.
- Buyer-side literacy: vendor FDE, partner-delivered FDE, and internal FDE. Success is the enterprise’s ability to run and change the system.
- Career paths: product engineering, deployment leadership, founding, internal FDE, buyer-side work.

### What belongs in tangents

The core must make a learner competent across the engagement. Depth in one stack or sector is a later course. See the tangent catalogue below.

## Cross-check against public competency maps

| Source | What it contributes | How the flagship uses it |
| --- | --- | --- |
| [CSIA draft 5D](https://www.csia.org.cn/files/2026/12/571971c6f9ea40fba1aa278710b01ed3.pdf), December 2026 | Discover, Design, Deliver, Distill, Drive; 15 skills; six knowledge areas; six professional qualities; business results rather than go-live | Cross-check. Recheck after 22 January 2027. |
| [Zhejiang trial standard](https://zjrb.zjol.com.cn/html/2026-12/20/content_3955603.htm?div=-1) | Dual tracks; six domains; acceptance on effect, efficiency, use, and compliance | Capstone grading dimensions. Provincial trial. Official standalone PDF was not retrieved. |
| [AIIA/T 0356-2026](https://www.dcits.com/news-and-insights/content-269-7433-1.html) | Organizational delivery maturity, five domains | Firm-level map. Full text was not public. Do not merge unlike scales. |
| [AWS Partner FDE](https://skillbuilder.aws/certification/credential/partner-fde) Ground / Orchestrate / Prove | Trusted data and ontology; dependable agents; evals, security, operations | Technical spine for Phases 3 and 4 |
| Anthropic 13-step playbook | Prioritize, discover, design, eval, shadow, go live, sustain | Studio operating procedure |
| IIT Delhi 70/30 build-to-deliver | Five portfolio builds and a live defense | Assessment shape, with more field craft |
| [IIIT Bangalore](https://www.iiitb.ac.in/executive-post-graduate-programme-in-forward-deployed-ai-engineering) | Discovery, SOW, DPDP, demo, handover, demo day | Closest institute analogue; flagship goes deeper on access politics, productization, and evidence |
| IIT Kharagpur | Capstone graded on technical delivery, client communication, and economics | Capstone weights |
| IIT Hyderabad draft syllabus | Retrieval, ontology, identity, evals, handover, postmortem | Agents and systems depth. Core still owns discovery and commercial judgment |
| [UNI7 FDE residency](https://vest.uni7.edu.br/cursos/fortaleza/uni7-sete-de-setembro/bacharelado-em-inteligencia-artificial/56.1_56.330.1) | Embedded work in a partner organisation | Residency shape. 120 hours is too short for the flagship |
| LearnFDE | Integration before AI; engagement management; interview | Useful free outline; flagship adds live defense, ethics, and productization |
| [KleenPulse](https://kleenpulse.github.io/forward-deployed-engineering/index.html), [Asresh](https://github.com/Asresh/fde-curriculum), thepandanlabs | Job-shaped lessons; permissioned retrieval; handover as a phase | Free lesson shape. Flagship adds graded practice, politics, and productization |
| [Subh24ai handbook](https://github.com/Subh24ai/FDE-handbook) | Production, customer politics, handover, field-to-product | Closest open textbook breadth. Still a reading handbook |
| [Richard Xu](https://github.com/RichardXu001/the-fde-handbook) and Fan Bing | Adoption, handover, productization, ethics afterword | Commercial and ethics literacy. Free to read; commercial reuse is restricted |
| Anthropic Notes from the Field | Access as the long pole; shadow mode; named owner; sustain | Studio operating procedure |
| Vaughan handbook TOC | Discovery of work, knowledge, and systems; evals; handover; judgment | Closest book-shaped map of the craft |
| Ghanemzadeh TOC | Echo/Delta, scope-validate-deliver, evals as spec, cargo cults, buyer note | Useful sequence; grade the 95% claim and the Echo/Delta redefinition |
| [邴越 TOC](https://fdeopen.com/book) | Field diagnosis, delivery gates, manufacturing IT/OT | University-press specimen. Grade the sales claim |
| [Eric W TOC](https://leanpub.com/fde-step-by-step) | One engagement, evals as acceptance, incident, handover, second customer | Lab-book shape. The finance problem stays original |
| [Farooq playbook](https://www.kobo.com/ie/en/ebook/forward-deployed-engineering-playbook) TOC | Agent harnesses, RAG, multi-agent, voice, observability | Agents tangent |
| Fan Bing TOC | Problem, customer, activation, renewal, scale, ethics | Commercial and adoption literacy |

### CSIA draft, used as a cross-check

Instrument: 中国软件行业协会, 《前线部署工程师（FDE）能力评价标准》征求意见稿. Cover prints **T/SIA 074-2027**. The 21 September 2026 co-drafter call proposed **T/SIA 074—2026**. Teach the numbering disagreement. Consultation notice: [CSIA](https://www.csia.org.cn/content/6584.html).

Printed definition: an FDE is rooted in the business site; treats business results rather than feature go-live as the delivery test; fuses AI with business systems and processes; completes scene definition, prototype validation, engineering delivery, and effect evaluation; drives adoption; supports continued operation; and deposits field experience as reusable methods and assets.

Four personal grades: Engineer, Intermediate, Senior, Expert. Three role types: business-type, technical-type, and product-type. Evaluation of FDE work covers technical effect, business value, and user adoption.

5D skills, 15 items:

| Code | Skill items |
| --- | --- |
| D1 Discover | Business diagnosis; scene definition and value judgment; AI boundary and expectation management |
| D2 Design | Prototype design and build; goal setting and effect evaluation |
| D3 Deliver | Software engineering and integration; data and knowledge engineering; AI application build; quality and iteration; platform and toolchain |
| D4 Distill | Experience and method deposit; technical-asset reuse |
| D5 Drive | Field collaboration; adoption drive; security, compliance, and accountability |

Six knowledge areas: industry and business; LLM capability and limits; AI engineering methods; enterprise systems and integration; data and knowledge governance; compliance and risk, including prompt injection, API abuse, audit, and exit.

Six professional qualities: customer orientation and accountability; boundary awareness; learning and insight; initiative; stress tolerance, including 驻场; empathy and influence.

Evaluation: practical exam plus project-result review for skills; theory exam for knowledge; behavioral observation for qualities. Evidence includes delivery artifacts, third-party acceptance, and business-effect proofs. Universities: theory-to-practice hours at least 1:1.

Figure 5-5 capability matrix is cited in the draft. The PDF text extract did not recover the matrix cells. Do not invent core-versus-general weights.

Huawei uses **前沿部署工程师**. CSIA uses **前线部署工程师**. Same English title. Two Chinese renderings.

### Zhejiang trial standard

Instrument: 浙江省人工智能学院, 《前线部署工程师（FDE）三级人才能力标准（试行）》, released 19 December 2026. Reports call it 全国首份. That is a press claim. It is a provincial trial standard. Additional reports: [The Paper](https://www.thepaper.cn/newsDetail_forward_34749576), [China Daily](http://zj.chinadaily.com.cn/a/202612/21/WS6b28d6e6e4b0e14252fd28fa.html).

Printed frame: dual tracks, three levels, six domains, four acceptance dimensions.

Dual tracks: engineering-technology, which must add scene diagnosis; business-expert, which must add prototype practice. Same standard. Same-level mutual recognition.

Six domains, as named in local reports:

1. Demand diagnosis and value definition
2. Solution design and technical fit
3. Data governance and model evaluation
4. System integration and operational assurance
5. Application operations and effect verification
6. Organizational collaboration and experience reuse

浙企AI+ is a related platform, not the standard. Its [homepage](https://fde.zheqiai.com/) markets FDE-A/B/C certificates and a five-stage method without printing the five stage names.

### AIIA/T 0356-2026

Organizational maturity specification for firms that do FDE delivery.

Five domains named by a drafting participant: business-advisory capability; engineering delivery; project management; outcome evolution; organizational collaboration and support.

The 20-item list in secondary reprints is not opened standard text. L1–L5 descriptions were not retrieved. Do not merge this scale with [Yonyou’s 基础/增强/先进 claim](https://www.yonyou.com/news/9593) or with Tencent’s CAICT product inspection at 三级.

### What regional maps add

Discover, Design, and Deliver overlap heavily with Western practitioner accounts. The distinctive additions are:

- **Distill as a grade.** CSIA D4, Zhejiang domain 6, AIIA 成果演进, Alibaba 能力转移, Tencent 沉淀, Huawei 攒得下资产.
- **Compliance as a graded domain.** CSIA KA6 and D5.3 include audit, human takeover, exportability, and a platform-replaceable exit. Zhejiang’s fourth dimension is 合规. [Tuwaiq](https://tuwaiq.edu.sa/bootcamp/wEWRebgL/view) names PDPL and NCA. India pages name DPDP and the EU AI Act.
- **Business-result acceptance.** CSIA defines the job by business results. Zhejiang grades business change and personal contribution. IIT Kharagpur puts 30% of the capstone on economics. [Devoteam Day 2](https://www.oss.ventures/blog/devoteam-oss-ventures-forward-deployed-engineer-programme) is reading a P&L.
- **Human–AI duty split.** CSIA D1.3.
- **Eval leakage.** CSIA D2.2.
- **Dual entry.** Zhejiang technical versus business tracks; CSIA three role types; Fastcampus A/B tracks. The flagship still requires production software.

Do not collapse unlike scales: CSIA four grades, Zhejiang L1–L3, Alibaba L1–L3, AIIA L1–L5, Japan Association 5–1, [FDE検定 Level 1](https://www.iotcert.org/fdekentei/level1-kentei/). Title inflation as onsite outsourcing remains the local warning: 驻场, 客先常駐, K-FDE as SI resident staff, French *régie*.

## The non-negotiable artifacts

By the end of the flagship, every graduate has produced and defended:

1. A qualification memo, fit diagnostic, working-team roster, and week-one infrastructure request list.
2. A discovery pack: workflow map, stakeholder map, nouns and verbs, evidence ledger, baseline.
3. A scoped brief or SOW with non-goals and an acceptance bar.
4. A working production slice in a constrained environment.
5. An eval suite the customer could own.
6. A security and governance note, including an authority-boundary diagram for any agent.
7. A runbook and handover pack.
8. An executive readout.
9. A field note proposing one reusable pattern, plus an FDE brain entry: question, lesson, playbook.
10. A case-study critique that grades evidence quality.
11. A failed-engagement postmortem, or a live-but-unused adoption incident.
12. A Day-2 operations note from a simulated week after go-live.
13. A live defense covering architecture, economics, security, adoption, ethics, and exit.
14. An NHS FDP claim grade, a one-page AWS-versus-Infor IP redline, and a customer-selection memo that can say no.
15. A three-posting classification that applies the production-code, post-go-live ownership, and field-to-product filters.

The fuller portfolio table is in [`04-assessment.md`](04-assessment.md).

## Six-week intensive feeder

The intensive is a feeder. A learner who finishes it can describe an engagement, write a scoped brief, and defend an eval plan.

**Honest claim.** Simulated engagement, interview-shaped work samples, a defended scoping and eval plan. Not job-ready FDE.

O’Reilly’s five-week intensive and Maven’s six-week agent bootcamp already exist. This feeder is longer on discovery and evals, and shorter on production ownership, than the flagship.

**Who it is for.** Engineers testing whether FDE work fits them. Flagship applicants who need a shorter first proof. Hiring managers who want a shared vocabulary before the 36-week program.

| Week | Focus | Artifact |
| --- | --- | --- |
| 1 | Job test, three-posting classification, diagnostic | Role brief and posting read |
| 2 | Discovery on a contradictory brief | Workflow map and recap |
| 3 | Access, hostile data, identity constraint | Access plan and data-readiness note |
| 4 | Scope, non-goals, least-autonomous design | Brief and adaptation memo |
| 5 | Eval plan and a thin spike | Golden-set plan and spike |
| 6 | Defense of the plan; interview drills | Scoping defense and hiring exercises |

The intensive has no production handover test and no live customer. It uses the same finance problem, and stops at scoping and an eval plan. Simulation only, labeled as simulation. It does not award a Defended flagship certificate, a job, or a placement.

A learner who passes the intensive diagnostic and the week-6 defense may enter the flagship at Phase 1 or Phase 2, depending on the engineering bar. Intensive weeks do not replace flagship gates G1 through G8.

Hours: about 12 to 15 hours a week for six weeks. About 72 to 90 hours.

## Tangents and later specialization courses

The flagship is the trunk. A tangent never replaces the core. A person who only knows agents is not yet an FDE. A person who only knows a sector and cannot ship is not yet an FDE.

The 2026 market splits along four axes: who employs the engineer, what they build, what constrains the deployment, and whether the seat is actually software engineering. Teach that classification in the core. Use the tangents for depth.

Each tangent below is a candidate standalone course. Duration is a design range.

### How to choose a tangent

- Weak on agents or evals after the core: T1 or T2. Those tangents add depth. They do not replace Phase 3.
- Targeting Databricks, Snowflake, or a data-platform FDE seat: T3
- Targeting a lab: T4
- Targeting Palantir or Foundry-like platforms: T5
- Targeting defense or public sector: T6
- Targeting a hospital or payer: T7
- Targeting a bank, insurer, or payments firm: T8
- Targeting a factory or energy site: T9
- Targeting voice or contact-centre work: T10
- Targeting a life-science or drug-development customer: T17
- Already inside an enterprise: T12. Buyer literacy itself is already in the core.
- Moving toward lead or Echo work: T13 or T14

### T1. Agents and agentic systems, depth

**Length:** 6 to 8 weeks. **For:** learners who completed the core agent modules and still need production depth.

Agents, MCP, and evals are core. This tangent covers multi-agent orchestration only when evals justify it, production eval operations, AgentOps, and coding-agent review at customer scale.

Include: harness design, skills, MCP server design, identity for agents, trajectory evals, failure clustering, AgentOps.  
Market analogue: Hamza Farooq’s Maven bootcamp and IIT Hyderabad’s build phase. Those are agent courses with FDE branding. This tangent is the honest version of that depth, after the core. Optional method text: [Gulli, Agentic Design Patterns](https://link.springer.com/book/10.1007/978-3-032-01402-3).

### T2. Evaluation engineering

**Length:** 4 to 6 weeks. **For:** learners who will own quality on FDE teams. [FDE Factory](https://www.fdefactory.ai/cohort-02)’s “Forward Deployed Eval Engineer” title is a market signal.

Include: golden sets, SME review UIs, judge calibration, trajectory grading, release gates, production-trace mining, customer-owned eval assets. Husain and Shankar are the method core.

### T3. Data platform and lakehouse FDE

**Length:** 6 to 8 weeks. **For:** Databricks, Snowflake, Google Data Cloud, and similar seats.

Include: SQL and Spark at production level, lakehouse foundations, de-identification, semantic layers, SQL agents, lineage, cost. Job posts in this cluster ask for Python, SQL, and evals.

### T4. Frontier-lab deployment

**Length:** 6 weeks. **For:** learners targeting OpenAI, Anthropic, and similar lab or DeployCo seats.

Include: working at the model frontier, framing capability gaps for research, eval-driven feedback to product, Codex or Claude Code harnesses, skills and plugins, when not to fine-tune. OpenAI’s essay is the primary reading: start with the outcome, make the team obsolete, go find the harder problem.

### T5. Ontology and operational platforms

**Length:** 6 weeks. **For:** Palantir Foundry/AIP and similar operational platforms.

Include: data integration, ontology as operational model, workflow apps, access control, AIP-style bootcamp discipline, field-to-platform feedback. Distinguish the human FDE from Palantir’s AI FDE product. [Palantir Learn](https://learn.palantir.com/page/certification-framework) certifies Foundry and AIP skills. Teach vendor platforms as specimens.

### T6. Defense, intelligence, and public sector

**Length:** 6 to 8 weeks. **For:** cleared or clearance-track engineers, and commercial engineers who will touch government customers.

Include: doctrine versus commercial metaphor, clearance and citizenship constraints, ATO/RMF literacy, IL5/IL6 literacy, DDIL and air gap, contractor status, travel, dual-use ethics, procurement nouns that are not the FDE title.

Teach four separations: uncleared staff cannot “just remote in”; a FedRAMP authorization is not a customer ATO for the FDE-built system; IL6 is a SECRET enclave with extra citizenship limits; a working demo can still be blocked from production. Dual-use ethics uses Palantir’s human-rights policy, [EFF’s outcome test](https://www.eff.org/deeplinks/2026/04/palantir-has-human-rights-policy-its-ice-work-tells-different-story), and the 2026 OpenAI and Anthropic defense statements as texts. A policy PDF is not proof of outcomes. EFF’s operational-use claims rest on testimony, leaks, and advocacy.

High-level only. No exploit content. No classified interiors. No targeting detail.

### T7. Healthcare and provider FDE

**Length:** 4 to 6 weeks. **For:** hospital, payer, and health-system deployments. Keep this separate from life sciences.

Include: PHI, HIPAA, human verification, clinical workflow, FHIR/HL7 literacy, Epic/Cerner/Athena-class integration, evidence grading of clinical outcome claims.

### T8. Financial services

**Length:** 4 to 6 weeks. **For:** banking, insurance, payments, and regulated review workflows.

Include: maker-checker, audit trails, PCI, model-risk conversations, reconciliation, why compliance can be a design input rather than a late veto.

### T9. Manufacturing and industrial

**Length:** 4 to 6 weeks. **For:** factory, energy, and supply-chain deployments.

Include: MES/ERP literacy, work orders, quality issues, OT/IT boundary, on-prem and air-gap commercial constraints, operator shadowing.

### T10. Voice and realtime agents

**Length:** 4 weeks. **For:** contact-centre and field-voice deployments.

Include: latency budgets, telephony basics, conversation evals, handoff to humans, multilingual constraints. OpenAI’s Presence story is a productization specimen.

### T11. Developer-tools and coding-agent FDE

**Length:** 4 to 6 weeks. **For:** Cursor, Cognition, GitHub Copilot, and similar seats.

Include: customer repositories, permission modes, review, migration programs, measuring engineering change, exit test that the customer keeps using the tool. Cursor’s public FDE talks emphasise configurability and the working team that remains. Assign the Cursor, Cognition, Decagon, and Factory talks as comparative cases. They do not share one FDE definition. Vendor outcome percentages stay labeled as claims until the measurement method is shown.

### T12. Internal and buyer-side FDE

**Length:** 4 to 6 weeks. **For:** enterprise employees who will absorb vendor work and keep systems alive after exit.

Include: Gartner’s three-phase buyer model, contract questions, internal embedding, vendor dependency, capability transfer as a deliverable. Anthropic Frontier Academy is aimed at this population. The tangent should teach the buyer’s job. Cuofano, Clark, and Vijayaragavan are buyer and operating-model readings. Assign them only after the TOC or chapter list has been retrieved. Clark’s 50-chapter TOC was not retrieved. [Cuofano](https://businessengineer.ai/p/the-state-of-the-forward-deployed).

Separate three buyer situations: vendor or lab FDE, partner-delivered FDE, and internal FDE. Internal FDE can recreate the same failure mode inside the firm: permanent glue, no handover, shadow IT. Read a live internal posting for handover, reuse, and anti-glue language. Red-team a live SOW for IP, knowledge transfer, exit, devices, residency, named staff, and a capability metric. If scope is already clear, a services model may be cheaper.

### T13. Deployment strategist and forward-deployed product

**Length:** 4 weeks. **For:** Echo-like seats, forward-deployed PMs, and FDEs who must do both jobs.

Include: problem framing, lighthouse customer selection, executive narrative, adoption, commercial sequencing. Programming is useful. Palantir’s Deployment Strategist is the reference seat. [Niazi, Two Rooms](https://www.isbnsearch.org/isbn/9798150318601) is useful for Deployment Strategist literacy.

### T14. Leading an FDE practice

**Length:** 4 weeks. **For:** leads. [Rutgers EMBA](https://www.business.rutgers.edu/executive-mba)’s “leading teams of FDEs” is the managerial cousin. Rutgers pages print three names for the same leadership certificate.

Include: when not to build an FDE function, staffing, quality bars, productization mechanisms, utilization versus learning, the consulting trap, career ladders.

### T15. Consultancy and SI delivery

**Length:** 4 weeks. **For:** people joining Accenture, Deloitte, and similar titled practices.

Include: billable delivery, partner co-delivery, how to keep outcome ownership and handover inside a services model, how to detect FDE-washing from the inside.

### T16. Air-gapped, edge, and infrastructure FDE

**Length:** 4 to 6 weeks. **For:** defense-adjacent, semiconductor, private-inference, and disconnected industrial work.

Include: offline packaging, no-admin machines, edge and private inference constraints, transfer procedures, observability without vendor cloud. KleenPulse treats air-gap and edge as specialist lessons. They belong here, with a short literacy module in the core.

### T17. Life sciences FDE

**Length:** 4 to 6 weeks. **For:** drug-development, scientific operations, and inspection-ready deployments. Anthropic and OpenAI staff this as a named vertical.

Include: scientific workflow literacy, GxP and audit trails, evals of scientific work, partner-delivered architecture. Domain fluency is often the hiring gate. A bench-science degree is additional to the core engineering craft.

### T18. Cybersecurity deployment FDE

**Length:** 4 to 6 weeks. **For:** security-product and detection-and-response deployments. DeployCo staffs this as a named track.

Include: secure embedding, detection and response workflows, human oversight, access control, customer security review. Defensive only. No exploit procedures.

### T19. China and APAC operating course

**Length:** 3 to 4 weeks. **For:** learners who will work those markets after the core.

Include: local clouds, SI partnership, language and title culture, 驻场, 客先常駐, and K-FDE rebrands. Teach CSIA 5D, Zhejiang six domains, AIIA organizational maturity, and vendor credentials as maps. Cover Japan Association versus FDE検定 as different objects. Cover Fastcampus Track A versus Track B, Saudi PDPL and NCA, and Singapore AIAP scoping. This is a regional operating course.

### Tangents that should not be built

- A “prompt engineering FDE” course
- A multiple-choice CFDE clone
- A domain course that never ships software, sold as software FDE. Harvey’s legal engineers are a real adjacent seat.
- “Forward Deployed Eval Engineer” as a separate profession. Evaluation is a core skill and a depth tangent.
- China or APAC as a craft of its own. Local title inflation and outsourcing rebrands are real. The engagement craft is shared.
- An EMBA certificate in “leading FDEs” sold as if it made the graduate an FDE.
- A course that freezes one 2026 agent framework as the profession

### Sequencing recommendation

Build the flagship first. Buyer-side literacy, agents, MCP, and evals stay in the core.

First tangent wave, ranked by how different the stack, law, or operating model is:

1. T3 Data platform / lakehouse
2. T6 Defense and public sector, only with instructors who know the constraint record
3. T5 Palantir / ontology platforms
4. T7 Healthcare
5. T8 Financial services
6. T17 Life sciences

Second wave:

7. T16 Air-gap and private inference
8. T15 Consultancy / SI
9. T12 Internal / buyer-side
10. T10 Voice
11. T11 Coding-agent / developer tools
12. T18 Cybersecurity deployment
13. T9 Manufacturing
14. T1 and T2 as depth courses for graduates who need more agent or eval practice
15. T4 Lab practicum
16. T13, T14, and T19 as adjacent or regional tracks

Do not launch a tangent catalogue before the flagship has produced defended graduates.
