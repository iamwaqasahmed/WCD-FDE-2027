# Syllabus

Week-by-week teaching for the 36-week flagship. Architecture is in [`01-program.md`](01-program.md). Delivery is in [`02-delivery.md`](02-delivery.md). Labs, gates, and rubrics are in [`04-assessment.md`](04-assessment.md). Assigned readings are in [`05-operations.md`](05-operations.md). The finance problem’s required steps are in [`06-company-problem.md`](06-company-problem.md).

Each week is taught three ways: read the chapter, watch the unit, do the lab and, where the week has customer work, enter the simulation as the FDE. The whole syllabus stays on that one finance engagement. Healthcare is the next vertical.

Hours below are design ranges for a part-time cohort.

## Phase 0. Orientation and diagnostic

**Week 1. About 12 hours.**

**Read, watch, do.** Read the orientation chapter. Watch the job, a washed posting, and a diagnostic walkthrough. Enter the finance company at the level of the opening request, interview the CEO agent, and write what was claimed and what was not asked.

### Purpose

Put every learner on the same definition of the job, measure the real starting point, and route bridge work or tangents.

### Outcomes

By the end of the week the learner can:

- State the four-part functional test and apply it to three real postings
- Distinguish builder, adoption, domain, and services FDE
- Apply the three posting filters: production code in the customer environment, ownership after go-live, and a field-to-product loop
- Name their own gaps against the competency map
- Produce a one-page role brief: what they already do that transfers, and what does not

### 0.1 What the work is

- Function first, title second
- The engagement arc from qualification to distill
- Adjacent roles and why org placement changes the job
- Assigned: [Palantir, Dev versus Delta](https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87); [Palantir FDSE day](https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1); [Palantir Deployment Strategist day](https://blog.palantir.com/a-day-in-the-life-of-a-palantir-deployment-strategist-951cb59a5a96); [OpenAI, What FDE means](https://openai.com/index/forward-deployed-engineering-means/); [OpenAI FDE business page](https://openai.com/business/forward-deployed-engineering/); [Ramp, Forward Deployed Engineering](https://engineering.ramp.com/post/forward-deployed-engineering); [McGrew transcript](https://www.ycombinator.com/library/Mt-the-fde-playbook-for-ai-startups-with-bob-mcgrew); [First Round hiring piece](https://review.firstround.com/so-you-want-to-hire-a-forward-deployed-engineer/); [Cursor talk](https://ai.engineer/talks/APqXGyCoGW4-forward-deployed-engineering-at-cursor), for the no-go matrix

### 0.2 What the work is not

- Sales engineering, solutions architecture, staff augmentation, 客先常駐 rebrand
- FDE-washing and sparkling sales engineering, taught as claims to test. Product loop, outcome ownership, and buyer exit. If those fail, the work is consulting, sales engineering, or onsite staffing under a newer name
- Live washing specimens, labeled as snapshots: a deployed-engineer post that lists commission; a customer-engineering FDE whose duties are demos and utilization; a builder-shaped post filed under Sales; a billable FDE inside professional services
- Title collisions: internal factory FDE, inference-infra FDE, and hardware mission-software seats that reuse the letters
- Year bars. New-grad seats exist. Lab and hyperscaler FDE III seats usually hire a different profile
- Title arbitrage versus title inflation. Renaming work without changing it is inflation
- When a company should not hire FDEs. McGrew’s warning: a product that already scales does not need this motion
- Success is buyer independence. Implementation completion is an earlier milestone
- No regional certificate is a national licence. CSIA, Zhejiang, AIIA, Japan Association, Huawei, Tencent, and IIT certificates are different objects. Say that in week 1

### 0.3 Diagnostic

Admission is a work sample. These stations route. They are not the credential. Full station specs: [`04-assessment.md`](04-assessment.md).

1. Debug a small foreign service with incomplete docs. Inherit it.
2. Write SQL against a messy extract and explain the permission constraint.
3. A short applied-AI task with a tiny eval set.
4. Decompose a vague operational prompt into a v0.
5. A 20-minute standardized discovery conversation, then a one-page brief.
6. A short structured interview: drive, ownership, a failure, a time they taught someone.

Fail the engineering bar and the learner goes to the bridge. Putting weak coders in front of a customer is how fake live clients get hurt.

### Artifacts

- Role brief
- Diagnostic scorecard
- Three-posting classification: builder, sales rebrand, services, or internal, with the three filters written down
- Personal learning contract: core, bridge, and any tangent

### Assessment

Pass/fail on completion. The diagnostic routes. It does not rank learners for prestige.

### Instructor notes

Start with the job. Learners who cannot yet talk about the job will treat the rest of the program as an AI engineering course with customer flavour.

## Phase 1. Foundations

**Weeks 2–6. About 60 to 75 hours.**

**Read, watch, do.** Read the foundations chapters. Watch an FDE week, an inherited-code debug, an API failure, a discovery role-play, and evidence grading. Do the labs. In week 5, interview sponsor and operator agents and write the recap.

### Purpose

Build the production and professional floor. A learner who cannot ship a small service, read a customer’s week, or write a clear brief is not ready for field craft.

### Outcomes

- Ship a containerised service with tests, logs, auth, and a README a stranger can run
- Consume a third-party API under rate limits and partial failure
- Explain the FDE week without glamour
- Run a first discovery conversation and write back what was agreed
- Grade a public FDE case study for evidence quality

### Week 2. The role in practice

- A real week: discovery, broken integration, demo, scope conversation
- Builder versus adoption work
- Travel, onsite, and remote embedding. Physical presence is common
- Accountability. [Natalie Meurer](https://latent.space/p/forward-deployed-engineers-aiewf/)’s public line: accountability is the constant
- Grade a number before teaching it: forecast, preliminary study, posting index, vendor metric
- Labor snapshot: travel ceilings on vendor posts; no published burnout rate; pay series that do not measure the same thing
- International title literacy, short: Canada engineer-title rules; Singapore 2027 shortage-occupation listing; Japan, China, and Korea onsite-rebrand critiques
- Assigned: Palantir day-in-the-life; [Qureshi, Reflections on Palantir](https://nabeelqu.co/reflections-on-palantir); [Constantin, The Great Data Integration Schlep](https://sarahconstantin.substack.com/p/the-great-data-integration-schlep); [Mabrey, Sorry, that isn’t an FDE](https://tedmabrey.substack.com/p/sorry-that-isnt-an-fde); [Orosz](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers), as market reality; [Gartner 29 September 2026 prediction](https://www.gartner.com/en/newsroom/press-releases/2026-09-29-gartner-predicts-70-percent-of-enterprises-will-abandon-agentic-ai-built-by-vendor-forward-deployed-engineering-by-2028), labeled as forecast

Exercise: reconstruct one public deployment as a sequence of access, workflow, build, adoption, and leftover dependency. Mark what the source does not prove. Read three live postings. For each, record production-code requirement, post-go-live owner, product-loop language, quota or billable language, travel, clearance, pay type, year bar, and title-law risk. Classify the seat.

### Week 3. Production Python and service habits

- Readable production code, types, errors, retries, timeouts, circuit breaking
- FastAPI or equivalent, Pydantic contracts, structured logging
- Tests that fail for the right reason
- Git, review, and working in a repo you did not create
- Secrets and config in an environment you do not own

Lab L1: take an inherited messy service and make it shippable. Palantir’s public advice is the right instinct: engineers spend more time debugging code they did not write. [IIIT Bangalore](https://www.iiitb.ac.in/executive-post-graduate-programme-in-forward-deployed-ai-engineering)’s production-foundations course is the right difficulty. Bridge learners stay on this lab longer.

Exit gate G1: a working application plus a recorded walkthrough of a bug in code the learner did not write.

### Week 4. Enterprise APIs and sync

- API keys, OAuth2, SSO/OIDC as they actually appear
- Pagination, rate limits, backoff, idempotency
- Webhooks, signatures, duplicate delivery, dead letters
- Reading vendor docs fast
- [LearnFDE](https://learnfde.dev/curriculum.html)’s foundations bundle is a useful free analogue. The flagship keeps the integration core.

Lab L2: a vendor-API integration that survives 429s, verifies webhook signatures, and can be re-run safely.

### Week 5. First customer conversation

- Past behaviour. [The Mom Test](https://www.momtestbook.com)
- Operators versus sponsors. McGrew’s warning about building what a CIO asked for
- Stakeholders: buyer, technical contact, user, blocker
- Writing the conversation back
- The 90-second explain

Studio L3: a recorded discovery call with the finance sponsor and an operator. The customer cannot write a spec. The learner must leave with a problem statement.

### Week 6. Evidence and the first mini-capstone

- How to grade a case study: independent evaluation, customer claim, joint PR, marketing, contract existence
- Separate five kinds of evidence: demo anecdote, offline eval, shadow-mode grade, production metric, and causal claim
- Require the denominator, the window, and the judge. Deflection is not resolution until the metric definition is written down
- Identified versus realized savings
- The MIT 95% claim: preliminary methods, disputed paraphrase. Teach the deployment gap.
- NHS Federated Data Platform grading pack: NHS England case studies, OSR, Health Foundation, Foxglove, NAO, NDG, contract explainer. Assign each claim a grade. Separate causality, uptake, cost, lock-in, and access. The live [NHS England case-studies page](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/impact/case-studies/) says the views and data have not been verified or quality assured by NHS England.
- Mini-capstone brief

Mini-capstone M1: ship a small working tool for the finance company, containerised and documented, plus a one-page brief and a five-minute demo. [IIT Delhi](https://cepqip.iitd.ac.in/post/program/advanced-certificate-in-ai-forward-deployed-engineering-batch-2)’s week-4 mini-capstone is the right shape. Add a critique of one public outcome claim. The NHS pack is the preferred specimen.

### Artifacts

- Shippable service
- API/webhook lab
- Discovery notes and written recap
- Case-study grade, preferably the NHS FDP pack
- Posting read: three seats classified with the three filters, plus travel, clearance, pay type, year bar, and title-law risk
- Mini-capstone repo and demo

### Assessment

- Lab quality: correctness, failure handling, logs, README
- Discovery: questions asked, facts separated from assumptions, problem named before solution
- Mini-capstone: works, documented, demoed, and honestly scoped
- Evidence: MIT 95% labeled as a misquoted preliminary estimate; NHS claims graded as association or before/after unless a causal design is shown

### Assigned reading

- Mabrey, Sorry, that isn’t an FDE
- Gartner, 29 September 2026 prediction, labeled as forecast
- [MIT NANDA preliminary PDF](https://assets-eu-01.kc-usercontent.com/7ff82934-dc53-0199-2df4-63cc0bc840bc/1c9155fa-b0bf-4d3b-b3d6-edaf626f3f78/v0.1_State_of_AI_in_Business_2025_Report.pdf), plus one later 95% paraphrase
- NHS FDP grading pack: NHS England case studies, OSR, Health Foundation, Foxglove, NAO
- [FDE Council travel snapshot](https://www.fdecouncil.com/research/in-house-vs-consultant-fde/), labeled as postings
- [Levels.fyi FDE page](https://www.levels.fyi/t/software-engineer/title/forward-deployed-engineer), with the dated headline and the FAQ inconsistency taught together

### Tangent hook

Learners who fail the production diagnostic start the bridge track here. Learners who already ship production services may test out of Week 3 labs and spend the time on a foreign-repo debug.

## Phase 2. Field craft

**Weeks 7–12. About 75 to 90 hours.**

**Read, watch, do.** Read the field-craft chapters. Watch shadowing, operator interviews, a data-owner no, reconciliation, scoping, and a written refuse. Do the labs. In the simulation, interview operators, hear the data owner refuse, meet the CTO agent, and write proceed, delay, or refuse.

### Purpose

Teach the work that happens before a model is interesting: finding the real process, getting the data, living with identity and legacy systems, and writing a scope a customer can sign.

This is the phase most AI bootcamps skip. Practitioners say it consumes the calendar.

### Outcomes

- Map a current-state workflow, including exceptions and workarounds
- Inventory systems, data, tools, and owners
- Negotiate a realistic access plan, including synthetic data while production access clears
- Load disagreeing exports without losing rows or money
- Write a scoped brief with non-goals, baseline, and acceptance bar
- Decide that a use case is not ready, or should not be built

### Week 7. Discover the work

- Qualify the engagement first. OpenAI’s public bar: a clear objective, domain experts, system access, and a way to measure progress. If existing capabilities already solve the problem, an FDE is typically not needed. McGrew’s rule: if every customer can be treated the same, do not use this motion.
- Ask who the working team will be. A deployment with no customer counterpart is staff augmentation. Cursor’s public line: building alone in a cubicle is a problem.
- Fit diagnostic before the build: Cursor’s maturity-by-customization matrix, First Round’s company-fit test, OpenAI’s four engagement conditions.
- Two processes: the written SOP and the work people actually do
- Shadowing. Watching beats asking. Collect the customer’s nouns and verbs.
- Interview method: past behavior. The Mom Test. Story questions: “tell me about the last time.” [UK GDS observation](https://www.gov.uk/service-manual/user-research): write what you saw, then interpret.
- Sales calls and support tickets are inputs. Discovery interviews are a different method.
- Exception archaeology
- Baseline metrics: volume, cycle time, error rate, quality measure
- Anthropic’s discovery method: deep dives, one business owner who can settle disputes, recordings, an Agent Requirement Document started on day one
- Vaughan’s split: discover the work, discover what people know, discover the systems
- Anti-patterns: pitching in the first conversation; asking “would you use this?”; interviewing only the sponsor; taking the request as the problem; conference-room requirements

Studio: observe the finance workflow in the simulation. Produce a current-state map and a list of exceptions.

### Week 8. Discover the knowledge and the politics

- Tacit knowledge. Why interviews fail
- Four kinds of knowledge: written, spoken, habitual, forbidden
- Data owners as gatekeepers
- Access as a security and political negotiation
- AWS’s public sequencing: synthetic data can start the build while higher-privilege access clears. [AWS FDE page](https://aws.amazon.com/ai/forward-deployed-engineering/)
- Named identity, least privilege, and why a shared vendor login is unacceptable

Studio L4: a data-owner role-play. The DBA, legal, or security owner says no. The learner writes the access request, proposes a snapshot or masked alternative, replans the eval set, and still does not promise standing admin access.

Also due this week: a week-one infrastructure request list. [Anthropic’s field notes](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build) say 14 of 15 recent deployments started without the needed infrastructure. The list names systems, APIs, credentials, network path, test environment, SME time, and the security-review path.

### Week 9. Enterprise data

- Hostile CSVs, PDFs, scans, spreadsheets
- ETL kept separate; skip-and-report; idempotent upserts
- SQL forensics on undocumented tables
- Reconciliation when two systems disagree
- Data contracts, lineage, quality checks
- Documents at scale, honestly

Lab L5: load two exports that disagree, reconcile them, and produce a short data-readiness note. [KleenPulse](https://kleenpulse.github.io/forward-deployed-engineering/index.html) treats this as core. So does the flagship.

### Week 10. Systems, identity, and integration design

- Inventory from the desk outward
- Systems of record versus systems of convenience
- ERP, CRM, ticketing, document stores as integration surfaces
- SOAP, XML, and other legacy contracts the customer still runs
- SSO, SCIM, roles, row-level security
- The interface ladder: UI, export, API, database, file drop
- When IT will not allow the sync pattern you prefer

Lab L6: an integration design for a customer estate with one undocumented system and one permission constraint. Include the audit trail.

### Week 11. Qualify, scope, and write the brief

- Is the use case ready? Systems, process knowledge, data access, people, security path. Anthropic’s readiness checkpoint
- Agent-shaped or not. Rule out deterministic code, classical ML, and an existing product first
- Always be scoping. Ramp’s tension with “generalize the work” is the taste of the role.
- One-page brief and SOW: problem, user, baseline, slice, non-goals, decision rights, access, success test, exit criteria, owner
- RAID log: risks, assumptions, issues, dependencies. [Codebasics](https://codebasics.io/live-bootcamp/fde-bootcamp-ai-engineers-cohort) treats this as core scoping craft. So does the flagship.
- [Glean’s public line](https://www.fdehub.org/p/define-the-problem-not-the-build): define the problem and the success metrics. If capacity is full, ask what to drop.
- Saying-no drills: is this FDE work; is the requester the workflow owner; is the urgency real; is there a workaround; would other customers benefit; is there a named working team; where must a human remain; what is the exit; if we add this, what do we drop; if we are the wrong tool, say so
- Productization Decision Record: configuration, customer-specific, or reusable. [Bhatnagar’s FDE-RE Layer](https://doi.org/10.1109/RE68928.2026.00035) is a practitioner framework. The author says it is not empirically validated. Use the artifacts.
- Value hypothesis and cost of being wrong

Studio: turn a deliberately vague enterprise ask into a one-page brief and a SOW. IIIT Bangalore scores this on the questions asked. The flagship does the same, and adds a written “no” or “not yet” option. A learner who immediately opens API docs fails the scoping oral.

### Week 12. Field-craft mini-capstone

The learner works from the finance company’s materials so far: stakeholder quotes, a messy extract, a partial system inventory, and a security constraint.

Deliverables:

- Workflow and stakeholder maps
- Evidence ledger: observation, assumption, claim
- Data-readiness and access plan
- Scoped brief with non-goals, decision rights, and exit criteria
- Productization Decision Record
- A thin technical spike that proves one integration path
- A decision record: proceed, delay, or refuse

### Artifacts

- Qualification memo
- Week-one infrastructure request list
- Workflow map
- Knowledge and data-owner notes
- Reconciled dataset and data-readiness note
- Integration and identity design
- Brief and SOW
- Field-craft capstone pack

### Assessment

- Discovery quality: operators heard, exceptions captured, baseline named
- Data work: no silent drops, reconciliation explained
- Scope: non-goals present, acceptance bar testable, AI treated as one option
- Professionalism in the data-owner and sponsor conversations

### Assigned reading

- Constantin, data-access politics
- Qureshi, integration and onsite learning
- [Ganesh, nouns and verbs](https://latent.space/p/forward-deployed-engineer-best-practices/)
- Som Nath, Monday discovery and four-way triage
- [Ramp AI Engineer talk](https://ai.engineer/talks/ITMXwI6QL6A-forward-deployed-engineering-is-done-at-ramp), for the Friday-night SAP scoping drill
- Anthropic Notes from the Field, agent playbook, discovery and readiness sections
- Anthropic infrastructure note, for the week-one request list
- Mabrey, Sorry, that isn’t an FDE
- [IBM Coursera discovery course](https://www.coursera.org/professional-certificates/ibm-forward-deployed-engineer-for-enterprise-ai), used as a requirements specimen
- Vaughan, discovery of work, knowledge, and systems. [Leanpub](https://leanpub.com/fde-handbook)
- 邴越, chapters 4–6, field diagnosis and delivery gates. Grade any sales claim on the [author site](https://fdeopen.com/book). Press page: [Tsinghua University Press](https://www.tup.com.cn/booksCenter/book_11842501.html)
- Eric W, discovery through scope chapters, as a lab specimen. Write the original finance problem. [Leanpub](https://leanpub.com/fde-step-by-step)

## Phase 3. Production AI

**Weeks 13–19. About 90 to 105 hours.**

**Read, watch, do.** Read the production-AI chapters. Watch the adaptation decision, permissioned retrieval, a bounded agent, MCP, an eval gate, and traces. Do the labs. Use company documents and permission rules from the simulation when the lab needs customer-shaped data.

### Purpose

Teach the AI systems an FDE actually ships in 2026, and the judgment to use less AI when less AI is the right design. Tools will change. The decisions will not.

### Outcomes

- Choose among no-AI, deterministic code, retrieval, workflow, and agent
- Build permission-aware retrieval on messy customer documents
- Build a bounded tool-using agent with a harness, stop conditions, and human approval on writes
- Write an eval suite from production-shaped cases and use it as a release gate
- Defend cost, latency, and failure behaviour to a customer
- Explain model limits without theatre

### Week 13. Models, context, and the adaptation decision

- What a model can and cannot be trusted to do
- Tokens, context, caching, structured outputs, fluent failure
- Context engineering: what enters the window, and why less is often more
- Prompt versus long context versus retrieval versus fine-tune
- Model choice on evidence, including open-weights and customer-hosted constraints
- Gayle’s deployment stack: model, actions, knowledge, runtime. [Author page](https://padengayle.com/book)
- Late-2026 field practice: lab FDEs often prompt and retrieve first, and rarely fine-tune for one customer task. Teach the decision procedure, and teach the disagreement. Databricks posts still list fine-tuning. Air-gapped or latency-bound seats may still adapt open-weight models.

Lab L7: a model-adaptation memo for a real scenario, with a context budget and a cost estimate. The memo must say why fine-tuning is or is not justified.

### Week 14. Retrieval that survives the customer

- Ingestion is the ceiling
- Chunking, including tables and scans
- Hybrid search, reranking, citations, abstention
- Permission-filtered retrieval. The right answer for the wrong reader is a failure
- Freshness and ownership of the pipeline
- When retrieval distracts

Lab L8: RAG on messy enterprise documents, with citations and a retrieval eval. Include permission-denied cases and unanswerable cases. IIT Delhi’s week-10 mini-capstone is the right shape.

### Week 15. Tools, workflows, and agents

- A tool is a typed contract
- Fewer, sharper tools
- Workflow versus agent. [Anthropic’s public advice](https://www.anthropic.com/engineering/building-effective-agents): start with the simplest pattern that works. That essay is from 19 December 2024. Teach the decision rules. The live page notes that much of the tooling landscape has changed.
- The agent loop without a framework, then with a harness
- Stop conditions, budgets, stuck detection, escalation
- Human approval for irreversible writes
- Durable HITL: a workflow that can wait days, survive a crash, and not repeat a side effect
- Classify each action as automatic, human-confirmed, or human-decided
- [Databricks four patterns](https://www.databricks.com/blog/ai-architecture-patterns-regulated-industries): deterministic control plus agentic reasoning; agentic execution plus deterministic judge; agentic reasoning plus human authority; bounded autonomy. Choose the pattern before choosing the agent
- Skills as packaged procedure. MCP gives access. Skills teach how to use that access for a workflow.
- Start with one loop. Add sub-agents only for a measured reason: context isolation, permission boundary, or parallel throwaway work. Anthropic’s late-2026 field notes say many deployments improved after folding routers and specialists back into one loop.

Lab L9: a support or operations agent that can answer from documents and take one guarded action.

### Week 16. MCP, identity, and customer systems

- MCP as a door to customer systems
- Tools versus resources
- Act as the user
- Least privilege for agents
- Designing MCP servers around tasks
- Protocol servers as handover artifacts

Lab L10: wrap a legacy or awkward system behind an MCP server with useful errors and scoped credentials.

### Week 17. Evaluation as specification

- Golden sets from production-shaped data
- Error analysis on traces before fancy graders
- Binary pass/fail on named failure modes. Likert scores hide disagreement.
- Deterministic checks first; LLM-as-judge only with calibration against human labels
- Grade the transcript and the outcome. The agent’s claim that it succeeded is not the outcome.
- Capability evals for hill-climbing, and regression evals that must stay near pass
- Trajectory evals: tool choice, forbidden actions, stop behaviour
- Held-out sets, versioned sets, regression gates
- Eval sets that match live distribution. Leakage from the demo set into the held-out set is a fail condition
- Turning acceptance criteria into graders
- Husain and Shankar as method readings
- Eval product names change. The graded skill is the harness, the failure taxonomy, and the release gate.

Lab L11: an eval harness that blocks a release when a previously passing case fails.

### Week 18. Guardrails, cost, and observability

- Input and output validation
- Prompt injection and tool abuse, taught as defensive design. [OWASP LLM Top 10](https://genai.owasp.org/llm-top-10/)
- PII handling and privacy-aware logs
- Tracing model calls, tool calls, retrievals, cost, latency, and version
- Cost per completed task. Cache first. Change model last.
- Hard cost ceilings and fallbacks
- The pre-production checklist
- Production bar: one governed route to customer systems, a transcript of every run, and quality evals on realistic data
- Coding agents may write glue. The learner still reads the trace, reviews the diff, and rejects an unauthorized change.

Lab L12: harden the week-15 agent. Produce a trace a stranger can debug, and a cost note.

### Week 19. Production-AI mini-capstone

Build a customer-style assistant or workflow agent that:

- Uses the customer’s documents or records
- Takes at least one real action through a tool or MCP server
- Filters by permission
- Ships with an eval suite, traces, guardrails, and a cost/latency note
- Includes a written decision: why this design, and what was deliberately left unautomated

Learners on the agents tangent add multi-agent orchestration or voice. The core capstone stays bounded.

Optional teaching object: one FDE-Gym or Baidu FDE-Bench case. Grade the learner on the constraints, eval, and delivery plan the agent skipped. These benchmarks test agents. They are not studies of the human job. Scores from the three public objects that share an FDE-Bench name stay separate.

### Artifacts

- Adaptation memo
- Retrieval system and retrieval eval
- Bounded agent
- MCP server
- Eval harness and release gate
- Hardened service with traces
- Production-AI capstone repo and defense

### Assessment

- Design judgment: simpler options considered
- Retrieval: permission failures counted as failures
- Agent: unsafe writes blocked; loops bounded
- Evals: cases look like production; a regression is caught
- Defense: the learner can explain a failure from a trace

### Assigned reading

- Anthropic, Building effective agents, and the Notes from the Field playbook
- Anthropic infrastructure note
- Databricks, four architecture patterns. Choose the pattern before the agent
- OpenAI Jarvis, evals as the production bar
- Husain, evals writing
- Gayle, deployment stack chapter, early release
- IIT Hyderabad session list, used as a depth menu for the agents tangent
- Farooq playbook chapters on harness, RAG, evals, used as technical depth. [Kobo](https://www.kobo.com/ie/en/ebook/forward-deployed-engineering-playbook) lists the ebook for 24 February 2027. ISBNsearch dates the Packt print, ISBN 978-1-80882-079-3, to 9 December 2026. Teach the date split. Assign only when a copy is in hand.
- [Kleppmann and Riccomini](https://martin.kleppmann.com/2026/03/24/designing-data-intensive-applications-2e.html), selected DDIA chapters on nonfunctional requirements and distributed-systems trouble
- Lakhera and Kodenkiri, only as optional Kubernetes or cloud-lab refreshers

### What this phase refuses

- A frozen 2026 framework list as the syllabus
- Multi-agent systems as the default
- Fine-tuning as a rite of passage
- Demo accuracy as proof

## Phase 4. Enterprise delivery

**Weeks 20–25. About 75 to 90 hours.**

**Read, watch, do.** Read the delivery chapters. Watch constrained deploy, security role-play, shadow, Day-2, adoption, ethics refusal, handover, and readout. Do the labs. In the simulation, sit the security interview, refuse a harmful ask with the HR or people agent, hand over to the receiving owner, and present to the CEO agent.

### Purpose

Take a working system through the part of the job that kills pilots: customer environment, security review, operations, adoption, handover, and the productization note.

### Outcomes

- Deploy into a constrained customer-like environment
- Pass a security and governance review
- Run shadow mode and a go/no-go on evidence
- Train operators and measure adoption
- Hand over a system another engineer can run
- Write a field note that separates customer-specific work from a reusable pattern
- Present an executive readout tied to a baseline

### Week 20. Deploy into their world

- The deployment spectrum: laptop, vendor cloud, customer VPC, on-prem, air gap
- Containers, CI into an environment you do not fully control
- SSO, secrets managers, egress, proxies
- Working without production admin rights
- Environment contract: what they run and what they allow
- The infrastructure that is usually missing at kickoff: backend access, frozen eval snapshots, a governed tool gateway, a runtime that matches evals and production, transcript storage with retention and SSO, an eval harness, and CI that promotes only versions that pass regression evals
- Transcript stores belong inside the customer network. Transcripts inherit whatever the agent read.
- AWS Ground / Orchestrate / Prove as a technical checklist. [AWS Partner FDE](https://skillbuilder.aws/certification/credential/partner-fde)

Lab L13: a deployment package a customer platform team could review: container, identity, secrets, rollback, smoke test.

### Week 21. Security, governance, and the review

- Threat model for an embedded engineer and for an agent
- Trust boundaries, tenancy, audit logs
- Prompt injection, poisoned retrieval, tool misuse
- Excessive agency. Assume every granted permission will be used.
- The lethal combination: private data, untrusted content, and a path to send data out. Cut a leg, usually exfiltration.
- Agent identity separate from the user, the runtime, and the tool call
- Regulated architecture: decide what the agent may reason about, what it may do, and what must stay outside its authority. Databricks’ field line: the agent can investigate the control; it cannot become the control.
- Governance record: purpose, data, evals, owner, human review, retirement
- Sector overlays at literacy level: HIPAA, PCI, GDPR, DPDP, SOC 2. PHI needs a BAA before access. “The engineer is only helping” does not remove business-associate status
- Named identity, least privilege, topology, data class, device, logs, residency. High-level only
- Contract questions: who owns field-built code, prompts, evals, connectors, and runbooks; knowledge transfer as a deliverable; exit if the internal team is not ready; customer modification rights; residency of prompts, logs, and embeddings; whose device holds customer data; vendor-access audit logs; internal owner after week one; six-month independence
- AWS FDE Terms versus Infor FDE Terms as an IP contrast. AWS assigns Developed Content to the customer and lets it run without AWS Delivery Tools. Infor owns the work product and licenses it until the Order Form ends. Contract text, not daily practice. [AWS Terms](https://aws.amazon.com/legal/fde_terms/); [Infor Terms](https://dam.infor.com/api/public/content/b5c5c4d63ebe413e8b74ff649414edfa?v=de9ed090)
- U.S. copyright default as literacy: vendor employees usually create vendor-owned software unless the contract assigns it. [17 U.S.C. 101](https://www.law.cornell.edu/uscode/text/17/101); [17 U.S.C. 201](https://www.law.cornell.edu/uscode/text/17/201)

Studio L14: a security-review role-play with the finance company’s security agent. The learner must answer as the counterpart to the customer’s security team. High-level defensive practice only. Also due: a one-page redline of the finance engagement SOW against AWS versus Infor.

### Week 22. Shadow mode, Day-2 ownership, and the ship decision

- Production setup and smoke test
- Shadow mode beside the current process
- Go/no-go on the acceptance bar agreed earlier
- Named owner, rollback trigger, on-call
- Sampled QA after go-live. SOP change forces an agent or eval change
- Drift, cost per case, incident writing
- Why demos lie

Lab L15: run the Phase 3 system in shadow against a held-out live-like stream. Write the ship decision with evidence. Then run a simulated Day-2 week: one incident, one cost or drift alert, one SOP change, and a sampled QA note.

### Week 23. Adoption and change

- Go-live is one milestone. Increased usage is not automatically business value.
- Training by doing. Knowledge is not ability.
- Why people override, and why override must be allowed
- Champions, threatened experts, anxious managers, job-fear
- Workflow redesign. Shatzkamer’s line is the teaching point: an agent built from the process as written automates work nobody performs. [Microsoft Frontier](https://devblogs.microsoft.com/microsoft-frontier-company-engineering/transformation-capacity-ai-pilot-to-production/)
- Freeze the new way of working as an SOP, including human takeover
- ADKAR as a diagnostic. Prosci’s published adoption figures are vendor claims.
- Executive writing: situation, complication, question, answer. Include the bad news.
- Zhejiang acceptance dimensions: effect, efficiency, use, compliance

Studio L16: an operator training session and an adoption plan. Measure use. Include a live-but-unused case: the system is in production and operators still keep the spreadsheet.

Ethics drill, same week: the customer asks for covert employee scoring, or asks the readout to report deflection as resolution. Grade the refusal, the honest metric, and the residual harm to the people whose work is being automated.

Customer-selection memo: refuse a customer, a data use, or a workflow, and document why. Separate vendor policy, advocacy, and government or customer use. NHS access, Palantir’s human-rights policy, [EFF’s outcome test](https://www.eff.org/deeplinks/2026/04/palantir-has-human-rights-policy-its-ice-work-tells-different-story), and the 2026 OpenAI and Anthropic defense statements are the reading pack. Company statements are claims. EFF’s operational-use claims rest on testimony, leaks, and advocacy.

### Week 24. Handover and the autonomy ladder

- Observer, co-builder, autonomous operator
- Runbooks, admin surfaces, eval ownership, SOP updates
- Documentation that survives
- The permanent-crutch anti-pattern. Gayle: a deployment that depends on you is a deployment that failed
- The six-month test: can they extend the system without you?
- Exit test: the customer team can run a normal day and an exception day, explain the eval baseline and rollback trigger, change a rule and re-evaluate, name the owner after week one, and show usage rather than only go-live
- Exportability: knowledge, configuration, eval sets, and run data must be able to leave with the customer
- Hypercare: the first weeks after handover, with a named owner and a rollback path. [Salesforce’s partner delivery model](https://appexchange.salesforce.com/learn/fde-partner-network) names this. Most bootcamps stop at demo day.

Lab L17: a handover pack. A different learner must operate the system from the pack alone, including one exception path.

### Week 25. Distill, economics, and the executive readout

- Always be scoping versus generalize
- Configuration, connector, or platform capability. Som Nath’s four-way triage.
- Friday fold-back. If Friday does not happen, the week was consulting.
- Field note: pattern, second-tenant test, what must not travel to the next customer
- Split generic parts from tenant-specific parts. CSIA Distill asks for that split before reuse
- Business-result acceptance: effect, efficiency, use, compliance
- FDE brain: question, reference, lesson, playbook, then reusable skill. PostHog’s compounding ladder.
- Second-use-case test. Microsoft’s line: if the second use case costs as much as the first, the team built a project rather than a capability.
- Unit economics, cost to serve, identified versus realized value
- Executive readout: outcome, evidence, risk, ask
- Productization often fails. Teach the organizational conditions that make Distill possible

Mini-capstone M4: executive readout plus field note plus handover pack for the Phase 3 system, now deployed, shadowed, and handed to another learner.

### Artifacts

- Deployment package
- Security and governance note
- Shadow-mode report and ship decision
- Adoption plan and training record
- Handover pack and runbook
- Field note
- Executive readout

### Assessment

- Deploy: runs in the constrained environment; rollback works
- Security: least privilege, audit, honest residual risk
- Ship decision: evidence against the pre-agreed bar
- Handover: another learner can operate it
- Distill: reusable pattern named; customer secrets stay out of the pattern
- Readout: business metric, baseline, and what did not work

### Assigned reading

- [AWS FDE public method](https://aws.amazon.com/ai/forward-deployed-engineering/) and FDE Terms. Also [AWS announcement](https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers) and [professional-services URL](https://aws.amazon.com/professional-services/forward-deployed-engineering/)
- Infor FDE Engagement Terms, as the IP contrast
- NHS England FDP FAQ, NDG access response, privacy notice, and contract explainer, for the customer-selection memo. No NHS England page titled “access statement” was found on 31 December 2026.
- Gartner, 29 September 2026 prediction, labeled as forecast
- [Forrester buyer expectations](https://www.forrester.com/blogs/fdes-are-everywhere-what-b2b-leaders-should-expect/), November 2026
- Anthropic playbook, shadow mode through sustain
- Anthropic infrastructure note: missing access at kickoff is the usual schedule risk
- PostHog, what FDE teams get wrong
- Som Nath, Friday fold-back
- Microsoft Frontier essay on process as written versus process as performed, and the second-use-case test
- AWS FDE pages, as a 2026 hyperscaler pattern. Separate operating claims from marketing
- [a16z Palantirization essay](https://a16z.com/the-palantirization-of-everything/), for the platform boundary
- [Factory talk](https://ai.engineer/talks/wpOA-UXynoM-forward-deployed-engineering-is-done-at-factory), for agent readiness and customer-owned traces
- [Decagon talk](https://ai.engineer/talks/7wu2hsRfvV0-forward-deployed-engineering-is-done-at-decagon), for custom work that must become self-serve
- KleenPulse handover lesson and [Asresh](https://asresh.github.io/fde-curriculum/) chapters 18–19, as free specimens of handover and honest value readout. Write original labs.
- Fan Bing afterword and Richard Xu parts 4–5, assigned as commercial and ethics literacy. Both texts restrict commercial reuse. Teach the ideas.
- Ghanemzadeh, buyer note and cargo-cult chapter, with the 95% claim graded
- [Cuofano](https://businessengineer.ai/p/the-state-of-the-forward-deployed), wedge and residue hierarchy, as buyer-side context

## Phase 5. Studio

**Weeks 26–32. About 90 to 105 hours.**

**Read, watch, do.** Read the studio chapters. Watch the same finance engagement under pressure, including a mid-story shock and handover. Continue that engagement in the simulation: stay inside the finance company as the FDE, interview the cast, and carry the problem through adoption, handover, and readout.

### Purpose

Continue the same finance engagement end to end. The earlier phases taught the parts on that problem. The studio forces the parts to collide: a contradictory brief, delayed access, a security objection, a moving stakeholder, and a handover to someone else.

### Engagement design

The studio stays on the finance problem in [`06-company-problem.md`](06-company-problem.md). Learners do not receive the instructor key.

The default studio is the interactive simulation: the finance company as agents, a harness, and learner-led interviews. A live or partner finance customer may replace the simulation when a sponsor, data rules, and a scoped outcome exist. The certificate must say which mode the cohort used. Simulation rules: [`02-delivery.md`](02-delivery.md).

### Week-by-week studio

**Week 26. Qualify and discover**

- Kickoff with sponsor and operators
- Qualification memo: outcome, sponsor, experts, access, measurement
- Week-one infrastructure request list
- Workflow map, stakeholder map, baseline attempt
- Readiness checkpoint
- Draft brief

Gate: no build starts until the brief names the user, the baseline, the non-goals, and the access plan.

**Week 27. Access and data**

- Data-owner negotiation
- Extract, clean, reconcile
- Identity and permission design
- Updated feasibility note

Gate: the team can show what data it has, what it does not have, and what it will do meanwhile.

**Week 28. Slice and eval**

- Smallest production slice
- Golden set v1
- First eval run
- Demo to operators on their data

Gate: eval cases exist before the demo is treated as progress.

**Week 29. Integrate and harden**

- Customer-system integration
- Permission filtering
- Guardrails and traces
- Security pre-review

**Week 30. Shadow and revise**

- Shadow mode
- Failure clustering
- Scope change handled in writing
- Acceptance bar locked

**Week 31. Adopt, hand over, and run Day-2**

- Operator training
- Runbook
- Another team operates the system from the pack
- Adoption metrics
- Simulated Day-2: sampled QA, one incident, rollback trigger, SOP change
- Cold handover: the receiving team follows the pack without the authors in the room

**Week 32. Distill and studio review**

- Field note
- Executive readout
- Studio review with instructors
- Individual contribution defense. Team success does not hide a passenger

### Roles inside the team

Rotate roles so every learner practises more than coding:

- Engagement lead: scope, stakeholders, readout
- Integration lead: data, identity, systems
- Evaluation lead: golden set, traces, ship decision
- Delivery lead: deploy, runbook, handover

On a three-person team, evaluation and delivery can combine. On a live customer studio, a faculty Echo plays sponsor and blocker.

### Artifacts

The full artifact pack from [`01-program.md`](01-program.md), produced under studio conditions.

### Assessment

Studio is 40% of the program grade. Weights:

- Outcome and eval evidence: 30%
- Field craft and scope: 25%
- Production quality and security: 25%
- Handover and distill: 20%

A beautiful demo with no evals fails. A strong model with no handover fails. A successful handover of the wrong problem fails.

### Instructor notes

Inject one mid-studio shock: access delayed, sponsor changes the metric, security rejects a tool, or operators refuse the new workflow. The grade includes how the team re-scopes.

## Phase 6. Capstone and defense

**Weeks 33–36. About 50 to 60 hours.**

**Read, watch, do.** Read the capstone chapters. Watch the same finance engagement finished with less scaffolding, then a defense specimen. Finish, hand over, and defend that same problem, then sit the live defense.

### Purpose

Prove the learner can finish the finance engagement with less scaffolding, hand it over, and defend the work to a hostile-but-fair panel. Then convert the work into a hiring pack.

### Capstone rules

- Same finance engagement. The capstone finishes, hands over, and defends that problem.
- Individual ownership, with optional specialist support from a teammate. The graduate must be able to own the engagement.
- Healthcare is the next vertical, after the finance problem has been written and taught. It is not a side track inside this flagship.
- AI is optional. A capstone that correctly refuses an agent and ships a deterministic workflow can pass.

### Week 33. Finish scope on the same finance problem

- Close remaining discovery gaps, readiness, brief, access plan
- Faculty review. A weak brief is sent back. Building early is a fail condition.

### Week 34. Capstone build and eval

- Production slice
- Eval suite
- Integration and security note
- Midpoint demo on customer-shaped data

### Week 35. Capstone harden, hand over, distill

- Shadow or equivalent evidence
- Runbook and handover
- Field note
- Executive readout
- Portfolio assembly

### Week 36. Live defense and career close

**Live defense, 45 to 60 minutes**

The panel includes an engineer, a customer-side reviewer, and a skeptic. The learner presents for 15 minutes, then takes questions. This is [Anjor’s murder board](https://anjor.xyz/writing/2026/10/17/grow-fdes/): defend the architecture to someone who will grill it.

Mid-defense, the panel changes one requirement. The learner must re-scope without abandoning the problem.

The panel scores:

1. Problem and baseline
2. Scope and non-goals
3. Architecture and constraints
4. Eval evidence and failure cases
5. Security and governance
6. Adoption and handover
7. Economics and honesty about what did not work
8. Distill: what would be reused, and what must not travel
9. Ethics and evidence: a refused ask, a failed case, and a metric with its definition

A learner who cannot explain a failure from a trace fails the defense.

**Hiring pack**

- Role narrative against the four-part test
- Two deployment stories: constraint, number, and one thing the learner chose not to do
- Artifact links
- Interview drills: decomposition, foreign-system learning, customer role-play, eval design
- How to read a posting and an offer: production-code requirement, post-go-live owner, product loop, quota or billable language, travel, clearance, pay type, year bar, title-law risk
- Honest target list: which seats the graduate’s years and customer work actually match
- NHS FDP claim grade, AWS-versus-Infor IP redline, and customer-selection memo
- 90-day plan for the first job

**Program retrospective**

Learners grade the program against the same evidence rules they were taught. If the cohort was simulated, they say so in the portfolio.

### Capstone grade

Capstone and defense are 40% of the program grade. IIT Kharagpur’s public split is a useful analogue: technical delivery, client communication, and economics. The flagship adds handover and evidence quality.

| Dimension | Weight |
| --- | --- |
| Technical delivery and production quality | 30% |
| Eval evidence and ship decision | 20% |
| Customer communication and adoption | 20% |
| Handover, exit, and distill | 15% |
| Economics and honest readout | 15% |

### Graduation standard

Graduate only if:

- Studio and capstone both pass
- Live defense passes
- Handover test passes: someone else can run the capstone system from the pack
- Evidence critique assignment from Phase 1 was completed, including the NHS pack or an equivalent public claim set
- Portfolio contains a failed case or a live-but-unused incident, and a Day-2 operations note
- Learner can label Gartner 70% as a forecast and MIT 95% as a misquoted preliminary estimate
- Learner can redline AWS versus Infor IP in one page and write a customer-selection memo that can say no

Attendance without a defended deployment is participation. Publish both tiers.

### After graduation

Tangents remain available. Alumni studio reviews, where graduates critique a new cohort’s defense, are part of the long-term design. The field stays current by practice.
