# Must-include map, start to end

This file lists what the flagship must teach. It is the content inventory. The phase files turn it into weeks.

The inventory is synthesized from the research corpus, live 2026 syllabi, book tables of contents, employer writing, and draft competency standards. Recurring modules in weaker courses are included only when the job actually requires them.

Named sources resolve in [`18-references.md`](18-references.md). The longer research bibliography is [`../research/08-bibliography.md`](../research/08-bibliography.md).

## 1. The field, the title, and the adjacent jobs

Must include:

- Function versus title. Teach the four-part test.
- Origins, taught as a range. Science 2009 and the 2010 court answers are stronger than later founder lore. Do not teach a single founding date.
- Historical ancestors: IBM customer engineers and systems engineers, CICS and HASP field origins, semiconductor FAEs, NVIDIA DevTech, premium support embeds, Japanese 客先常駐, Indian onsite delivery. Embedding is older than the title. Palantir’s distinctive claim is the productization loop.
- Palantir Dev versus Delta, and Echo / Deployment Strategist. Many 2026 startups have no Echo, so their FDEs do both jobs.
- Five-plus operating models: platform Delta; lab FDE plus a deployment subsidiary; hyperscaler deployment org; data-platform and SaaS FDE; application FDE under another title; consultancy FDE.
- Four jobs under one title: builder, adoption, domain, services.
- CSIA’s three role types as a cross-check: business-type, technical-type, and product-type. The flagship still requires production software. Dual entry is a routing fact.
- Business results, not feature go-live, as the delivery test. CSIA prints that definition. Zhejiang grades effect, efficiency, use, and compliance.
- Adjacent roles: solutions engineer, solutions architect, customer engineer, applied AI engineer, implementation consultant, internal FDE.
- How to read a posting: code ownership, customer-site work, org placement, travel, pay, year bar, and whether field learning can reach the product.
- Three posting filters, applied before keyword counts: does the seat require production code in the customer environment; who owns the work after go-live; does field work change the product. Quota or commission language is a sales signal even when the title says FDE. Hand-off after the sale is solutions engineering. Remaining after go-live to debug production is closer to FDE.
- Title collisions. The same letters also cover pre-sales deployed engineers, billable professional-services FDEs, internal factory or infrastructure FDEs, and inference-infra seats. Bloomberry’s 60/30/10 builder / sales-rebrand / internal split is an author’s classification of a January 2026 sample, not a measured field ([`18-references.md`](18-references.md) L1).
- Demand counts that treat the title as one occupation inflate the market. Consulting-firm posting volume is ads, not hires.
- Title inflation and FDE-washing. Teach students to test the work, not the letters. Distinguish title arbitrage from renaming work that did not change. Apply the product-loop, outcome-ownership, and buyer-exit test. Sources: Gartner, IDC, Mabrey, Orosz, Sutter, Sankar, a16z, Forrester ([`18-references.md`](18-references.md) D6–D12, R3, R25, R27). Label company rhetoric and analyst summaries as such.
- Year-bar honesty. Palantir and C3.ai still publish new-grad FDE seats. OpenAI, Google Cloud FDE III, Databricks, Scale Public Sector, and SpaceXSI cluster at about five years plus customer-facing production work. A course cannot manufacture that bar.
- What builder posts rarely require: a vendor FDE certificate, training a frontier model from scratch, or classic ML frameworks as the core. Paluch’s 2 October 2026 scan of 220 FDE-family posts found zero Claude, Anthropic, or OpenAI certifications named ([`18-references.md`](18-references.md) L2).
- Palantir’s experienced FDSE posts still lead with data, custom apps, and customer embedding. AI appears more in duties than as a hard candidate requirement. Teach that range. Do not treat every FDE seat as an LLM seat.

## 2. Production software craft

Must include:

- Production Python, and enough TypeScript to work in customer web systems. Other languages appear in defense and platform posts; teach transfer, not a language zoo.
- Working inside systems the learner did not write.
- APIs, auth, pagination, rate limits, retries, idempotency, webhooks.
- Testing, Git, code review, containers, CI/CD, secrets, structured logs.
- Debugging under customer constraints: no admin rights, incomplete docs, hostile exports.
- Coding agents as a force multiplier, with review, blast radius, and the risk of glue-code atrophy.

This is the bar Ramp treats as a pass, not the thing to over-optimize. Drive, empathy, and communication sit on top of it.

## 3. Data access, integration, and the politics of information

Must include:

- Data integration as the unglamorous core: gain access, clean, and put the data where the work can use it.
- Data-owner politics. Qureshi and Constantin are assigned readings. Some 8–12 week pilots were consumed by access fights. Teach the “no”: DBA refusal, legal hold, snapshot versus live, who may approve a replica, and how the eval set changes when production access does not arrive.
- Messy sources: PDFs, scans, spreadsheets, undocumented tables, disagreeing exports.
- Legacy contracts the customer still runs: SOAP, XML, file drops, and systems with no API.
- Inheriting undocumented customer code. Map it, write characterization tests, and do not rewrite it on day one.
- ETL that skips and reports bad rows rather than crashing or silently dropping them.
- SQL, lineage, data contracts, and reconciliation.
- Identity, permissions, row-level access, audit trails.
- De-identification of PCI and PHI where the engagement requires it.
- Ontology and semantic modeling as a way to make enterprise objects usable. Teach the idea. Do not freeze one vendor’s ontology product.

## 4. Applied AI systems

Must include:

- Model properties that change the build: non-determinism, context limits, cost, latency, fluent failure.
- Prompting, structured outputs, context engineering, and model choice on evidence.
- The decision: do not use AI; use deterministic code; use retrieval; use a workflow; use an agent; fine-tune only when the evidence says so.
- RAG on messy enterprise documents: ingestion, chunking, hybrid search, reranking, citations, abstention, permission-filtered retrieval, freshness. Eval cases include permission-denied and unanswerable questions.
- Tools, agent loops, harnesses, skills, MCP, and when not to use an agent.
- Multi-agent systems only when they earn their cost.
- Human review, shadow mode, and progressive autonomy.
- Durable HITL workflows that can wait, recover, and avoid repeating a side effect.
- Human–AI duty split: classify each action as automatic, human-confirmed, or human-decided. CSIA D1.3 is the public specimen.
- Cost, latency, caching, routing, and unit economics. Measure cost per completed task.
- The production infrastructure that is usually missing at kickoff: access, snapshots, tool gateway, matching eval and production runtime, transcripts, harness, CI gates.
- Skills as procedure, MCP as access. Start with one agent loop. Add sub-agents only when evals justify it.
- Voice and document vision as deployment surfaces, at core-literacy level. Deep voice work is a tangent.

IIT Hyderabad and Hamza Farooq’s Maven bootcamp go deep on harnesses, GraphRAG, and multi-agent systems. That depth belongs in the agents tangent. The core must still make a learner dangerous enough to ship a bounded agent and honest enough not to.

## 5. Evaluation as specification

Must include:

- Evals as the spec. Ghanemzadeh’s chapter title is right even if the book repeats the MIT 95% claim.
- Golden sets from production-shaped data, not cherry-picked demos.
- Eval sets that match live distribution. Leakage and overfitting are fail conditions. CSIA D2.2 is the public specimen.
- Binary or rubric grading, error analysis, held-out sets, regression gates.
- Trajectory evals for agents: tool choice, stop conditions, forbidden actions.
- LLM-as-judge, with calibration against subject-matter experts.
- Customer-agreed acceptance criteria before the build. Anthropic’s playbook is the clearest public specimen: accuracy, critical errors, human checkpoints, entitlements, interaction, business metrics.
- Production traces feeding the eval set.
- The customer owns the eval suite after handover.

Hamel Husain’s December 2026 remark that evals are the most important *technical* skill for FDEs matches what lab and data-cloud posts now ask. Palantir new-grad posts reviewed in the corpus do not name evals. Teach the skill anyway. The 2026 AI-FDE job requires it.

## 6. Discovery, scoping, and commercial judgment

Must include:

- Stated problem versus real problem. Watch operators. Collect the customer’s nouns and verbs.
- Stakeholder maps: sponsor, operator, data owner, security, finance, blocker.
- The Mom Test, Interviewing Users, and GDS observation as method, not as slogans.
- Discovery anti-patterns: sponsor-only interviews, future-opinion questions, taking the request as the problem.
- Always be scoping. Ramp’s rule. Question every requirement. Practise saying no.
- SOW or one-page brief: problem, user, baseline, slice, non-goals, decision rights, data access, success test, exit criteria, owner.
- RAID log: risks, assumptions, issues, dependencies.
- Productization Decision Record and requirement-drift log.
- Agent Requirement Document or equivalent, started on day one of discovery.
- Build nothing as a legitimate decision. Gayle’s early-release chapter is explicit: agent, worker, or no software at all.
- Value case, baseline metrics, and identified versus realized savings.
- Pricing literacy: subscription-bundled, professional services, outcome, sprint. ICONIQ found all of these. Teach the questions, not a fake market rate.
- When to walk away.

## 7. Enterprise delivery, security, and regulated work

Must include:

- Deployment topologies: vendor cloud, customer VPC, private link, on-prem, air gap.
- Named identity, least privilege, secrets, audit logs, customer devices and jump hosts.
- Security review as a parallel workstream from day one, not a week-before-go-live surprise.
- Prompt injection, tool abuse, PII leakage, tenant isolation. Defensive design only.
- Governance records: purpose, data sources, eval results, owner, human review, retirement.
- Sector overlays at literacy level: HIPAA, PCI, GDPR, DPDP, SOC 2, and for public sector FedRAMP / IL literacy. Defense depth is a tangent.
- Incident response, rollback, and customer-facing status writing.
- Production ownership after go-live: named owner, on-call, rollback trigger, sampled QA, drift and cost alerts, and SOP change that forces an agent or eval change. Anthropic’s public playbook ends at sustain, not at the demo.
- Contract questions: IP, knowledge transfer, exit, data residency. AWS FDE Terms and Infor FDE Terms take opposite IP positions. Teach students to read the contract.
- The contract questions a graduate must be able to answer: who owns field-built code, prompts, eval sets, connectors, workflows, and runbooks; whether knowledge transfer is a deliverable with its own acceptance test; the exit date if internal teams are not ready; whether the customer can modify the system without the vendor; where prompts, logs, embeddings, and support access reside; whose laptop or jump host holds customer data; which audit logs exist for vendor access; who the internal owner is after week one; whether the internal team can extend the system six months after handoff without a change order.
- U.S. copyright default, taught as literacy: a vendor FDE is ordinarily the vendor’s employee, so field-built software is usually vendor-owned unless the contract assigns it. Calling the work “work for hire” in conversation does not make commissioned software a work made for hire.

## 8. Adoption, communication, and handover

Must include:

- Demo craft without demo theatre. Their data. A fallback. Honest mock-versus-real.
- Executive readout tied to a business metric.
- Bad news early, with a plan.
- Training operators. Change management. Overriding the system is expected, not a failure.
- Adoption artifacts: named working team, SOP with human takeover, usage dashboard, reinforcement after go-live.
- The autonomy ladder: observer, co-builder, operator.
- Runbooks, admin surfaces, eval ownership, named internal owner.
- Hypercare after handover. Demo day is not the end of the engagement.
- Acceptance on operational evidence: effect, efficiency, use, compliance.
- The six-month test: can the internal team extend the system without a change order?
- Consulting courses that stop at the recommendation, the demo, or go-live are incomplete. Borrow problem definition and executive writing. Reject recommendation-only capstones.

## 9. Productization and field feedback

Must include:

- Gravel road to paved highway. McGrew’s metaphor.
- Always be scoping versus generalize. Ramp names the tension. Taste is the skill.
- Field notes that propose a reusable pattern. Som Nath’s Friday rule: if the fold-back does not happen, the week was consulting.
- Distinguishing configuration, connector, and platform capability.
- Why the loop often fails. Orosz and Gartner both say field learning rarely becomes core product. Teach the failure, not only the Palantir success story.
- Knowledge compounding: PostHog’s shared FDE notes are a specimen of Distill.

## 10. Judgment, ethics, evidence, and career

Must include:

- Facts, assumptions, unknowns. Decision records. Premortems.
- Critiques: consulting rebrand, buyer dependency, travel, burnout, representation.
- Grade a number before teaching it. Gartner’s 70% abandonment and less-than-20% productization figures are forecasts ([`18-references.md`](18-references.md) D8). The 70% figure is about abandoning vendor-built agentic systems, not a measured failure rate and not a forecast that firms will abandon the FDE practice itself.
- Buyer independence as the success test. Gartner’s buyer model: before signing, during delivery, exit. Implementation completion is an earlier milestone.
- NHS Federated Data Platform as a case-study grading exercise. Open NHS England case studies, FAQ, privacy notice, NDG access response, OSR, Health Foundation, Foxglove, NAO, and the contract explainer. No NHS England page titled “access statement” was found. Separate identified versus realized savings, before/after versus causal, module names, uptake versus benefit, and lock-in versus continuity of care. Official records usually say “Palantir engineers” or “supplier staff,” not the FDE title.
- MIT NANDA 95%: teach the deployment gap; do not teach 95% as a measured rate. The PDF is labeled preliminary. Fortune’s later paraphrase does not match the published sample sizes. If 20% piloted and 5% succeeded, that is not “95% of pilots failed.” Sources: [`18-references.md`](18-references.md) E1–E3.
- Ethical customer selection and contested customers. High-level, not a sermon. Students write a customer-selection memo that can say no. Separate vendor policy, advocacy, and government or customer use.
- Occupational ethics as graded cases, not only PII and SOC 2: data sovereignty, honest bad news, no lock-in by fear, displaced-worker harm, refusal of a harmful ask, and representation of what the technology can do. Fan Bing’s afterword is a public specimen of this list. Use it as a starting rubric. Do not copy a non-commercial text into a paid course.
- Evidence grading as a craft distinct from evals: separate demo anecdote, offline eval, shadow-mode grade, production metric, and causal claim. Require the denominator, the window, and the judge. Require a failed case in the portfolio.
- Failed engagements as teaching objects. A postmortem of a live-but-unused or refused deployment is part of the craft.
- Labor literacy: travel, clearance, pay-series disagreement, reading an offer. Separate posted base, self-reported total compensation, modeled estimates, visa wage filings, and official occupation wages. Teach Levels.fyi’s dated headline and its internal inconsistency. LinkedIn’s 18% figure is a 2025 U.S. hire share for women, not a share of all FDE workers. No published FDE burnout or attrition rate was found.
- International title and onsite-rebrand literacy: Canada’s engineer-title rules; Singapore’s 2027 shortage-occupation listing as an immigration signal; Japan, China, and Korea critiques of 客先常駐, 驻场, and SI resident-staff rebrands.
- Interview loops: decomposition, learning an unfamiliar system, customer simulation, ownership. Most job posts do not describe the loop. Teach official hiring pages. Treat third-party round names as candidate reports.
- Prerequisite versus course split. Require production coding, SQL, HTTP, Git, Linux, and clear written English. Spend course hours on discovery, enterprise integration, applied LLM systems, evals, security, handover, productization, and customer communication under pressure.
- Buyer-side literacy: vendor FDE, partner-delivered FDE, and internal FDE. Gartner’s before, during, and exit model. Success is the enterprise’s ability to run and change the system.
- Career paths: product engineering, deployment leadership, founding, internal FDE, buyer-side work.

## 11. What belongs in tangents, not in the core

The core must make a learner competent across the engagement. Depth in one stack or sector is a later course:

- Agent and eval depth, after the core modules
- Data platforms and lakehouse
- Frontier-lab practicum
- Palantir / ontology platforms
- Defense and public sector
- Healthcare, financial services, manufacturing, life sciences
- Voice and realtime agents
- Developer-tools FDE
- Internal / buyer-side FDE, after core buyer literacy
- Cybersecurity deployment
- FDE leadership
- Deployment strategist / Echo
- Consultancy and SI delivery
- Air-gapped and edge infrastructure
- China / APAC operating course

See [`11-tangents.md`](11-tangents.md).

## Cross-check against public competency maps

| Source | What it contributes | How the flagship uses it |
| --- | --- | --- |
| CSIA draft 5D, December 2026 | Discover, Design, Deliver, Distill, Drive; 15 skills; six knowledge areas; six professional qualities; business results rather than go-live | Cross-check. Not a licence. Recheck after 22 January 2027. |
| Zhejiang trial standard | Dual tracks; six domains; acceptance on effect, efficiency, use, and compliance | Capstone grading dimensions. Provincial trial, not a national standard. |
| AIIA/T 0356-2026 | Organizational delivery maturity, five domains | Firm-level map. Not a personal licence. Do not merge unlike scales. |
| AWS Ground / Orchestrate / Prove | Trusted data and ontology; dependable agents; evals, security, operations | Technical spine for Phases 3 and 4 |
| Anthropic 13-step playbook | Prioritize, discover, design, eval, shadow, go live, sustain | Studio operating procedure |
| IIT Delhi 70/30 build-to-deliver | Five portfolio builds and a live defense | Assessment shape, with more field craft |
| IIIT Bangalore | Discovery, SOW, DPDP, demo, handover, demo day | Closest institute analogue; flagship goes deeper on access politics, productization, and evidence |
| IIT Kharagpur | Capstone graded on technical delivery, client communication, and economics | Capstone weights |
| IIT Hyderabad draft syllabus | Retrieval, ontology, identity, evals, handover, postmortem | Agents and systems depth. Core still owns discovery and commercial judgment |
| UNI7 FDE residency | Embedded work in a partner organisation | Residency shape. 120 hours is too short for the flagship |
| LearnFDE | Integration before AI; engagement management; interview | Useful free outline; flagship adds live defense, ethics, and productization |
| KleenPulse, Asresh, thepandanlabs | Job-shaped lessons; permissioned retrieval; handover as a phase | Free lesson shape. Flagship adds graded practice, politics, and productization |
| Subh24ai handbook | Production, customer politics, handover, field-to-product | Closest open textbook breadth. Still a reading handbook, not a graded practicum |
| Richard Xu and Fan Bing | Adoption, handover, productization, ethics afterword | Commercial and ethics literacy. Free to read; commercial reuse is restricted |
| Anthropic Notes from the Field | Access as the long pole; shadow mode; named owner; sustain | Studio operating procedure |
| Vaughan handbook TOC | Discovery of work, knowledge, and systems; evals; handover; judgment | Closest book-shaped map of the craft |
| Ghanemzadeh TOC | Echo/Delta, scope-validate-deliver, evals as spec, cargo cults, buyer note | Useful sequence; grade the 95% claim and the Echo/Delta redefinition |
| 邴越 TOC | Field diagnosis, delivery gates, manufacturing IT/OT | University-press specimen. Grade the sales claim |
| Eric W TOC | One engagement, evals as acceptance, incident, handover, second customer | Lab-book shape. Studio packs stay original |
| Farooq playbook TOC | Agent harnesses, RAG, multi-agent, voice, observability | Agents tangent, not the whole course |
| Fan Bing TOC | Problem, customer, activation, renewal, scale, ethics | Commercial and adoption literacy; not a substitute for production engineering |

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

## Sources

Primary readings: [`18-references.md`](18-references.md) D3–D5, R1–R41. Evidence pack: E1–E14. Standards: C1–C16. Education market: U1–U30. Law: P1–P6. Pedagogy is in [`02-flagship-architecture.md`](02-flagship-architecture.md).
