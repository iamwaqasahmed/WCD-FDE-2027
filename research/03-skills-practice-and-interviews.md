# Skills, practice, and interviews

## What the work actually is

Across Palantir, OpenAI, Anthropic, Ramp, Snowflake, and Databricks, a week of FDE work usually mixes:

1. Discovery with operators and executives
2. Data access and integration
3. Prototyping on real or carefully governed data
4. Production hardening: auth, evals, monitoring, cost, latency
5. Adoption: training, workflow change, executive readout
6. Internal feedback: field notes, reusable patterns, product requests

PostHog’s February 2026 explainer lists a Palantir-like day: meet customers, design and write software, configure existing products, and send feedback home. Travel of 20–50% is common. Source: [WTF is a forward deployed engineer?](https://posthog.com/blog/forward-deployed-engineer)

OpenAI’s 2025 process, as described by Colin Jarvis to Gergely Orosz, had three phases:

- **Scoping**: a few days onsite, map processes, prototype with synthetic data
- **Validation**: build evals with users, hill-climb, report against objectives
- **Delivery**: smallest end-to-end slice, then production

Jarvis later described semiconductor, life-sciences, John Deere, tax, and telecom voice deployments in the October 2026 OpenAI essay.

Ramp’s Leo Mehr describes full-lifecycle ownership from prospect to long-tail support, and a pod model so FDEs can specialize in product areas.

## Technical skill clusters from job posts

### Software engineering

Almost every serious posting asks for production coding. Common languages: Python, TypeScript/JavaScript, Java, Go, C++. Palantir still lists Python, Java, C++, TypeScript. Stripe FDE posts emphasize full-stack TypeScript/React. Anduril software FDE posts mention Go, Rust, and Python.

Students need to debug systems they did not write. Palantir’s interview guides explicitly test working inside existing systems.

### Data and integration

Palantir FDEs spend much of their time on data integration. Sarah Constantin’s [The Great Data Integration Schlep](https://sarahconstantin.substack.com/p/the-great-data-integration-schlep) is required reading: much industrial data is paper, scanned PDF, or trapped in a machine; access is a political problem; cleaning is manual.

Snowflake and Databricks posts add SQL, Spark, lakehouse architecture, and migration. Google Data Cloud FDE posts add de-identification of PCI and PHI.

### Applied AI

2026 AI FDE posts repeatedly require:

- LLM APIs and model behavior
- RAG, embeddings, vector search
- Agents, tool calling, orchestration
- MCP servers, skills, and plugins (Anthropic, OpenAI, SpaceXSI)
- Evaluation frameworks, golden sets, regression gates
- Tracing, observability, guardrails, human review
- Cost, latency, and model selection
- Sometimes post-training: NVIDIA FDE posts require LoRA/PEFT, SFT, and RL familiarity

Aaron Levie’s May 2026 syllabus, quoted by The New Stack: CS foundations, systems thinking, business acumen, and fluency in coding agents, MCP, CLIs, and Skills. Source: [The New Stack, 16 May 2026](https://thenewstack.io/forward-deployed-engineer-fde-openai-google/).

Hamel Husain and Shreya Shankar’s evals writing is the practical curriculum for the measurement half of the job: error analysis, failure taxonomies, and product-specific evals rather than generic benchmarks. Sources: [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/index.html), [Evals FAQ](https://hamelhusain.substack.com/p/evals-faq).

### Cloud, security, and production

Posts ask for AWS, Azure, or GCP; containers; CI/CD; identity and access; secrets; audit logs; and on-call readiness. Regulated deployments add GRC, explainability, and launch criteria. OpenAI’s financial-services FDE post is a good specimen.

Defense roles add clearance, airgap, and sometimes hardware.

## Non-technical skills that employers actually test

From Palantir Delta interviews in the 2019 post:

- Technical decomposition of a high-level business problem
- Autonomy and technical intuition
- Judgment about whether to patch the platform or build a custom fast path
- User empathy, business-strategy curiosity, independence

From Ramp:

- Drive and work ethic as the best predictor
- Engineering fundamentals as a bar, not a perfection contest
- Customer empathy, including saying no
- Communication clear enough to lead a customer meeting
- Signals: teaching, service orientation, founder or early-startup background

From OpenAI and Anthropic posts:

- Ambiguity, calm under stakes, low ego
- Discovery with diverse stakeholders
- High agency and cooperation

From Lenny’s December 2026 conversation with Jack Gaul of Serval: communication, engineering, and product sense. Gaul said product sense is the hardest to hire. Source: [Inside tech’s fastest-growing role](https://www.lennysnewsletter.com/p/inside-techs-fastest-growing-role).

Nabeel Qureshi adds social and political skill: reading status, gaining trust, learning the customer’s vocabulary quickly. He credits *Impro* and *Interviewing Users* for part of that training.

Vinoo Ganesh’s practical heuristic: collect the customer’s **nouns and verbs** — the objects the business treats as real, and the ways those objects move — because almost none of that operating model is written down.

## Discovery methods worth teaching

- [The Mom Test](https://www.momtestbook.com/) — ask about past behavior, not compliments
- [Interviewing Users](https://rosenfeldmedia.com/books/interviewing-users/) — Palantir new-hire list, per Qureshi
- UK GDS [using in-depth interviews](https://www.gov.uk/service-manual/user-research/using-in-depth-interviews) — free public method
- Shadow-the-user sprints, as described by Foundation Capital
- Evidence ledgers: observation vs assumption vs claim
- Always be scoping: question the request before building it

## Delivery artifacts students should learn to produce

- Workflow map and stakeholder map
- One-page brief: problem, user, baseline, slice, non-goals, data access, success test, owner
- Decision record: manual vs deterministic automation vs AI
- Eval set and acceptance criteria
- Architecture with identity, data flow, and failure modes
- Runbook and handover pack
- Field note that proposes a reusable pattern
- Executive readout tied to a business metric

AWS’s FDE description is explicit about leaving systems, knowledge graphs, runbooks, documentation, and trained internal champions. Gartner’s three-phase model — before signing, during delivery, exit and independence — is a buyer-side checklist students should know even if they work for a vendor.

## Interview loops

### Palantir

Palantir does not publish a single FDSE loop. Its [Getting Hired](https://www.palantir.com/careers/getting-hired/) page says everyone starts with one or two phone interviews, then an onsite. Engineering competencies include writing good code, analyzing efficiency, navigating open-ended questions, solving technical problems, and working inside existing systems.

Candidate reports and prep sites describe a 3–4 week process: recruiter screen, technical screen, onsite rounds that may include decomposition, learning an unfamiliar codebase, re-engineering/debugging, coding, and system design, then a hiring-manager round. Behavioral questions are embedded in technical rounds. Sources: [Aced Palantir FDE guide](https://www.aced.io/guides/palantir-forward-deployed-engineer-interview), [Palantir FDSE process thread](https://www.reddit.com/r/cscareerquestions/comments/1gtsbuj/palantir_fdse_process/). Treat third-party interview reconstructions as unofficial.

### Other employers

- Anthropic: recruiter, technical use-case, coding, hiring manager, solution design, values. Secondary summaries; confirm with recruiters.
- Stripe FDE: secondary handbook describes web fundamentals, debugging, API-to-UI, scoping, AI-assisted coding, and a customer simulation.
- Google FDE interviews, per secondary comparison pages, emphasize coding, agentic system design, and production AI, while Customer Engineer interviews emphasize presentation and the technical win.
- Business Insider’s March 2026 first-person piece says FDE interviews combine coding with consulting-style case questions.

A curriculum should include mock loops: decomposition of a messy operational problem, debugging a foreign repo, a customer discovery role-play, and an eval design exercise.

## Career paths

Reported paths:

- FDE to product engineering (common at Palantir; many Devs started as Deltas)
- FDE to product or deployment leadership
- FDE to founder (Qureshi and Orosz both emphasize this; YC batches have been described as unusually rich in ex-Palantir founders)
- FDE to solutions, sales, or customer leadership
- Senior/Staff FDE as hybrid PM-engineer
- Internal enterprise FDE or AI CoE lead

Risks: thin career ladders at companies with tiny FDE teams; skill atrophy if the work stays glue-code; burnout from travel and utilization.

## Tools mentioned in 2026 sources

Not a required stack, but frequently named: Python, TypeScript, SQL, Spark, cloud IAM, Docker, GitHub, Cursor, Claude Code, Codex, MCP, LangChain, LlamaIndex, vector databases, Braintrust, LangSmith, Arize, Weave, Promptfoo, Snowflake Cortex, Databricks, Palantir Foundry/AIP, OpenAI Agents SDK.

Teach principles and a few representative tools. Do not freeze a 2026 tool list into a multi-year syllabus without a refresh cycle.

Practitioner weeks, Palantir decomposition/learning rounds, Bloomberry skill frequencies, burnout accounts, and conflicting pay snapshots are in [16-practitioner-skills-interviews-and-pay.md](16-practitioner-skills-interviews-and-pay.md).
