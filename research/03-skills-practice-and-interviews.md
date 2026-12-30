# Skills, practice, and interviews

This file describes the work. Named weeks, burnout accounts, and interview reconstructions are in [16-practitioner-skills-interviews-and-pay.md](16-practitioner-skills-interviews-and-pay.md).

## The actual sequence

Across Palantir, OpenAI, Ramp, and named practitioner essays, the work is a sequence:

1. **Discover the real problem.** The sponsor’s request and the operator’s workflow often differ. McGrew warned that the easier failure is building what a CIO asked for rather than what operators need.
2. **Negotiate access.** Constantin: data is often paper, scanned PDF, or trapped in a machine; access is political and security-constrained. Qureshi: some 8–12 week pilots were consumed by access fights.
3. **Integrate and clean.** This is still the unglamorous core. Lightcast’s 2026 skill comparison found FDE posts emphasizing AI, workflow management, and Python more than typical software-engineer posts. [Lightcast](https://lightcast.io/resources/blog/forward-deployed-engineer-ai-job)
4. **Ship a production slice.** Auth, evals, monitoring, cost, latency, human review.
5. **Drive adoption.** Training, workflow change, executive readout.
6. **Decide what to generalize.** Ramp: always be scoping, then generalize. OpenAI: raise the floor so the next customer needs less custom work. Som Nath: if Friday’s fold-back into the platform does not happen, the week was consulting.
7. **Hand over.** Runbooks, trained internal owners, exit.

OpenAI’s earlier process, as Jarvis described it to Orosz: scoping, validation against evals, then the smallest end-to-end production slice. His October 2026 essay adds the productization step: after semiconductor workflows reached production, Codex-centered harnesses removed about 90% of custom code, and a second team could be onboarded in a day after a two-month first deployment. [OpenAI](https://openai.com/index/forward-deployed-engineering-means/)

China’s December 2026 CSIA draft organizes the same work as 5D: Discover, Design, Deliver, Distill, Drive. That draft is a group-standard consultation text, not an employer interview loop. See [25-fourth-pass-addenda.md](25-fourth-pass-addenda.md).

## Technical clusters

**Software craft.** Production Python and usually TypeScript; sometimes Java, Go, C++, Rust. The scarce skill is debugging systems the engineer did not write. Palantir’s hiring pages test working inside existing systems. [Getting hired](https://www.palantir.com/careers/getting-hired/)

**Data and integration.** Access, formats, pipelines, permissions, audit. Snowflake and Databricks add SQL, Spark, and lakehouse work. Google Data Cloud FDE posts add de-identification of PCI and PHI. Defense posts add airgap, offline patching, and no admin rights.

**Applied AI.** LLM APIs, RAG, agents, tool calling, MCP, evals, tracing, guardrails, cost and latency. NVIDIA posts add post-training and inference optimization. Hamel Husain and Shreya Shankar remain the practical sources for error analysis and product-specific evals. [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/index.html)

On 7 December 2026 Husain wrote that the most important *technical* skill for FDEs is evals, and that crafting good evals also requires product taste and domain expertise. When asked about pre-engagement scoping, he replied that the post was about technical skill. Live X returned 403. A 7 December 2026 Wayback capture of the original status JSON, created `2026-12-07T18:42:38.000Z`, carries the same sentence. The reply “The post says technical skill” was readable on a dated mirror. [Wayback JSON](https://web.archive.org/web/20261207184238id_/https://twitter.com/HamelHusain/status/2130010111536185541), [Mirror](https://teapawt.net/HamelHusain/status/2130010111536185541)

His longer evals writing is not FDE-specific. It still maps onto what 2026 FDE posts now require: start with error analysis on 20–50 outputs; prefer binary pass/fail over 1–5 scales; write evaluators for failures you actually find; feed production traces back into CI evals. [Evals FAQ](https://hamel.dev/blog/posts/evals-faq/)

**Cloud, identity, and production.** AWS, Azure, or GCP; containers; CI/CD; secrets; audit logs; on-call. Regulated deployments add GRC and launch criteria.

Revelio’s December 2026 comparison: FDE posts mention customer-facing solution design and partner management about 10 percentage points more often than similar engineering posts. Deploying models, technical strategy, and delivering software appear in more than a third of FDE posts, and also in adjacent engineering posts. The distinguishing requirement is customer embedding. [Revelio](https://www.reveliolabs.com/news/tech/forward-deployed-engineer-jobs-salary)

## What live 2026 posts actually ask

Re-opened 30 December 2026. These are employer requirements, not a ranking.

| Employer | Production bar | Distinctive 2026 requirement | Experience / travel on the live post |
| --- | --- | --- | --- |
| Palantir FDSE new grad | Python, Java, C++, TypeScript/JavaScript; custom apps; LLM workflows | Day-1 ownership; stakeholder work from operators to executives | Commercial NY: graduating Dec 2026 / Spring 2027; 25–50% travel; $135,000–$145,000. Warp Speed: same pay and graduation line; travel up to 25%; U.S. Person. Other live new-grad posts use “2027 or before” or “2026 or 2027.” |
| OpenAI FDE NYC | Production frontend and backend in Python, JavaScript, or comparable stacks | Success measured by production adoption, workflow impact, and eval-driven feedback | 5+ years; travel up to 50%; hybrid 3 days in office |
| Anthropic FDE US | Python required; TypeScript, Java preferred | MCP servers, sub-agents, agent skills; evaluation frameworks | 4+ years; ~25% travel |
| Google Cloud FDE III GenAI | Python; production AI from conception to launch | Innovator-builder, not advisory; RAG and vector pipelines; multi-agent frameworks preferred | 5 years Python; in-person interviews in most instances |
| Google Cloud FDE III Data Cloud | Python and SQL; PySpark, BigQuery, Spanner, AlloyDB | De-identify PCI/PHI; lakehouse foundations for agents; train, evaluate, deploy | 5 years |
| AWS FDE | Production software; eval frameworks, RAG, agent tooling | Pods inside the customer; reusable architectures for the FDE practice | 3+ years non-internship SDE; 30–50% travel |
| Databricks AI FDE | Production GenAI; evaluation and optimizations | Professional services engagements; the live AI FDE page does not say “billable.” Not for new grads or entry-level | Travel once every 4–8 weeks |
| Snowflake Frontier FDE | Python and SQL; Snowpark, Cortex, agents | Minimum qualification: define quality metrics and run evals. Preferred tools: Braintrust, LangSmith, Arize, Weave, Promptfoo | 3+ years; at least 25% onsite. REQ21507 is Bengaluru and Mumbai. |
| Ramp AI Solutions FDE | Python, TypeScript/JavaScript, Java, Go | Strategist owns business discovery and ROI; engineer owns technical discovery, evals, and production | Travel up to ~50% |
| Anduril | Imaging: Python and C++; Production Technology: Python, TypeScript, REST | Not one job. Imaging keeps fielded systems alive; Air Defense is field operations; Production Technology is an internal factory embed | Imaging ~15% travel; Air Defense up to 80% of the year. Production Technology: IC 3+ years, $114,000–$152,000; Senior 8+ years, $130,000–$180,000. |

Palantir’s live FDSE posts reviewed here do **not** list evals as a named skill. Lab and data-cloud posts do. Sources: [Palantir Commercial new grad](https://jobs.lever.co/palantir/e500bcf3-19d8-4d3c-b340-4d76e4a55b40), [Palantir Warp Speed new grad](https://jobs.lever.co/palantir/66b495eb-aaf9-4bf9-a759-41854534add7), [OpenAI NYC](https://openai.com/careers/forward-deployed-engineer-(fde)-nyc-new-york-city/), [Anthropic](https://job-boards.greenhouse.io/anthropic/jobs/5302966008), [Google GenAI](https://www.google.com/about/careers/applications/jobs/results/127965694384841414-forward-deployed-engineer-iii-generative-ai-google-cloud), [Google Data Cloud](https://www.google.com/about/careers/applications/jobs/results/140180561342669510-forward-deployed-engineer-iii-data-cloud-google-cloud), [AWS](https://www.amazon.jobs/en/jobs/10618370/forward-deployed-engineer-aws-forward-deployed-engineering), [Databricks AI FDE](https://databricks.com/company/careers/open-positions/job?gh_jid=8410762002), [Snowflake Frontier](https://careers.snowflake.com/us/en/job/SNCOUSB9B411187DE248CE92CCD15F7CC20546EXTERNALENUSA276EB40644B43849D9ABAE1C263BAA6/Forward-Deployed-Engineer-Frontier-Engineering), [Ramp AI Solutions](https://jobs.ashbyhq.com/Ramp/b614563f-3ce6-4dca-b5ba-0e5a6c8bda27), [Anduril Production Technology IC](https://job-boards.greenhouse.io/andurilindustries/jobs/5309459007).

Among the nine employers checked, Palantir is the only one with a clearly live new-grad FDE track. OpenAI, Anthropic, Google Cloud US, AWS, Databricks, Snowflake, and Anduril posts reviewed here ask for years of prior engineering or customer-facing work. The Ramp AI Solutions FDE post, reopened 30 December 2026, printed no year bar. [Ramp AI Solutions](https://jobs.ashbyhq.com/Ramp/b614563f-3ce6-4dca-b5ba-0e5a6c8bda27) The Ramp Enterprise Product FDE post prefers 3+ years and does not state travel. [Ramp Enterprise Product](https://jobs.ashbyhq.com/Ramp/09360e92-fc95-4ba6-9611-dfefd60b13ce) Hatch’s December 2026 FDE posts asked 1–4 years. That is earlier than the lab bar.

## Judgment skills employers actually test

Palantir’s 2019 Delta interviews: technical decomposition, autonomy, judgment about patching the platform versus a custom fast path, user empathy, business curiosity. [Dev versus Delta](https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87)

Ramp: drive as the best predictor; engineering fundamentals as a bar; customer empathy, including saying no; communication clear enough to lead a customer meeting. Seven of 16 FDEs were former founders. [Ramp](https://engineering.ramp.com/post/forward-deployed-engineering)

Qureshi: social and political skill, reading status, learning the customer’s vocabulary. He credits *Impro* and *Interviewing Users*.

Vinoo Ganesh: collect the customer’s nouns and verbs — the objects the business treats as real, and how those objects move. His Phoenix story is the specimen: a store that behaved as specified until it ran against a bank’s production data. A blank timestamp fell through to epoch and the process died. “What we had never done was stand inside the building while the system ran against their production data.” [Latent Space](https://latent.space/p/forward-deployed-engineer-best-practices/)

Caylent CEO Val Henderson, quoted by CNBC: “The hardest thing to teach is the customer EQ.” And: “There is no compression algorithm for experience.” [CNBC](https://www.cnbc.com/2026/10/15/aws-anthropic-racing-to-deploy-army-of-specialized-ai-engineers.html)

## Discovery methods

- [The Mom Test](https://www.momtestbook.com/) — past behavior, not compliments
- [Interviewing Users](https://rosenfeldmedia.com/books/interviewing-users/)
- UK GDS [in-depth interviews](https://www.gov.uk/service-manual/user-research/using-in-depth-interviews)
- Shadowing operators, not only sponsors
- Evidence ledgers: observation vs assumption vs claim
- Always be scoping

## Artifacts the work produces

- Workflow and stakeholder maps
- One-page brief: problem, user, baseline, slice, non-goals, data access, success test, owner
- Decision record: manual vs deterministic automation vs AI
- Eval set and acceptance criteria
- Architecture with identity, data flow, and failure modes
- Runbook and handover pack
- Field note proposing a reusable pattern
- Executive readout tied to a business metric

AWS’s public FDE description is explicit about leaving systems, knowledge graphs, runbooks, documentation, and trained internal champions.

## Interviews

Palantir’s live getting-hired hub lists six competencies: the phone interview, writing good code, analyzing efficiency, navigating open-ended questions, solving technical problems, and working inside existing systems. There is **no official page titled “decomposition” or “decomp.”** The closest official pages are Solving Technical Problems and Navigating Open-Ended Questions. Official open-ended advice: articulate alternatives and trade-offs, then “Deliver a functioning idea first, then expand it afterwards.” Official process: one or two phone interviews, then onsite, in person or virtual. Candidate reports use “decomposition” / “decomp” and “learning” as round names; those names are not on the official hub. [Getting hired](https://www.palantir.com/careers/getting-hired/), [Open-ended questions](https://www.palantir.com/careers/getting-hired/navigating-open-ended-questions/)

OpenAI’s official interview guide is company-wide, not FDE-specific: résumé review, recruiter or hiring-manager intro, skills assessment, then finals typically 4–6 hours with 4–6 people. AI-tool rules vary by interview. [OpenAI interview guide](https://openai.com/interview-guide/) Anthropic’s candidate AI guidance, last updated 10 July 2025: Claude is allowed to polish an application and to prepare; take-homes and live interviews are without AI unless Anthropic says otherwise. Company-wide, not FDE-specific. [Anthropic](https://www.anthropic.com/candidate-ai-guidance) Google, AWS, Databricks, Snowflake, Ramp, and Anduril likewise publish company or engineering loops, not a numbered FDE round list. Google US FDE posts say that in most instances the position requires in-person interviews.

Candidate reports on Blind, Reddit, Glassdoor, and Taro describe take-homes, customer role-plays, dataset analysis, and architecture rounds. Those reports conflict, especially for OpenAI, Anthropic, Databricks, and Snowflake. Treat them as single unofficial accounts. Round-level detail belongs in [16-practitioner-skills-interviews-and-pay.md](16-practitioner-skills-interviews-and-pay.md).

A serious assessment still needs four exercises: decompose a messy operational problem, debug a foreign repo, run a discovery role-play, and design an eval.

## Career paths and risks

Reported paths: product engineering, deployment leadership, founding, solutions or customer leadership, internal enterprise FDE. Risks: thin ladders on tiny teams; glue-code atrophy; travel and utilization burnout; hiring managers later reading the resume as a customer-facing track. Orosz warned about the last of these.

ICONIQ found career pathing is the unsolved part of the model. Ramp puts FDEs on the engineering ladder. Some firms treat the role as a tour of duty. [ICONIQ](https://www.iconiq.com/growth/reports/the-fde-advantage-turning-deployment-into-compounding-value)

## Tools

Frequently named in 2026: Python, TypeScript, SQL, Spark, cloud IAM, Docker, Cursor, Claude Code, Codex, MCP, vector databases, eval and tracing tools, Foundry/AIP, Snowflake, Databricks. Teach principles and a few representative tools. Do not freeze a 2026 tool list.

Live Snowflake Frontier posts name Braintrust, LangSmith, Arize, Weave, and Promptfoo as preferred eval and observability tools. Other Snowflake Senior posts name a shorter or different list. Those products are general eval platforms. They are not FDE benchmarks. Palantir’s public Foundry docs use Forward Deployed Engineering for the human method and AI FDE for an interactive Foundry agent. OpenAI and Anthropic cookbooks are developer recipes. The human playbooks sit in Anthropic’s Notes from the Field and in OpenAI FDE posts. Agent-delivery benchmarks, GitHub handbooks, and interview-prep repos are inventoried in [26-open-source-benchmarks-and-tooling.md](26-open-source-benchmarks-and-tooling.md).
