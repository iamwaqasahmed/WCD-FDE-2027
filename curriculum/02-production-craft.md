# 2. Production craft

The learner then enters systems they did not write. The scarce skill is debugging a foreign estate and shipping a production slice the customer can run.

Skill clusters, live 2026 posts, and interview rules live in [research/03](../research/03-the-work.md).

## Why this is taught

[Palantir’s existing-systems page](https://www.palantir.com/careers/getting-hired/working-inside-existing-systems/) is the official hiring specimen for inherited systems. [Getting hired](https://www.palantir.com/careers/getting-hired/) and [writing good code](https://www.palantir.com/careers/getting-hired/writing-good-code/) sit on the same hub. [Constantin](https://sarahconstantin.substack.com/p/the-great-data-integration-schlep) records that customer data is often paper, a scanned PDF, or trapped in a machine. [LeadDev](https://leaddev.com/career-development/the-reality-of-being-a-forward-deployed-engineer-fde) records a legacy system with no data dictionary. [C3 AI federal FDE](https://c3.ai/job-description?gh_jid=8886602002) names disconnected on-prem work, offline patches, and Secret clearance. [Navi](https://jobs.ashbyhq.com/navi/b5d57289-83fa-45fd-9301-3cb0873e385e) names government computers without admin rights. [Qureshi](https://nabeelqu.co/reflections-on-palantir) treats data integration as the core of the work. [Ganesh](https://latent.space/p/forward-deployed-engineer-best-practices/) records a store that behaved as specified until it ran against a bank’s production data. Stand inside the building.

## Inherited systems and hostile data

Work inside systems the learner did not write. Inherited services, incomplete docs, no admin rights. Leave a rewrite for later unless the brief requires it. The research files name existing systems, missing dictionaries, paper, scans, and machine-trapped data. They do not inventory a named characterization-test method. Teach the estate problem from the sources above.

Customer estates are older than the demo stack. [Bloomberry](https://bloomberry.com/blog/i-analyzed-1000-forward-deployed-engineer-jobs-what-i-learned/) found integrating systems and APIs in 32% of a January 2026 sample of 1,000 posts, Python in 66%, and travel required in 68%. That 68% is a “travel required” share from a January 2026 posting sample. It is not a posting ceiling and not travel done. [Lightcast](https://lightcast.io/resources/blog/forward-deployed-engineer-ai-job) found FDE posts emphasize AI, workflow, and Python more than typical software-engineer posts. [Revelio](https://www.reveliolabs.com/news/tech/forward-deployed-engineer-jobs-salary) found customer embedding as the distinguishing requirement. [Google Data Cloud FDE III](https://www.google.com/about/careers/applications/jobs/results/140180561342669510-forward-deployed-engineer-iii-data-cloud-google-cloud) names Python, SQL, PySpark, and lakehouse work.

The research files do not name SOAP, XML, OAuth, pagination, rate limits, retries, idempotency, webhooks, or file drops as FDE duties. Teach integration against the interfaces the finance company actually has. If the technology chief will not invent an API that does not exist, the learner works with the interface that exists. That constraint is course design, grounded in Constantin’s hostile-data record and Bloomberry’s integration frequency.

## Shipping habits

[Research/03](../research/03-the-work.md) names a production cluster: cloud, containers, CI/CD, secrets, audit logs, and on-call. [Palantir writing good code](https://www.palantir.com/careers/getting-hired/writing-good-code/) is the official hiring specimen for code quality. [Ramp](https://engineering.ramp.com/post/forward-deployed-engineering) treats engineering fundamentals as the pass bar. Drive and communication sit on top of it. [Palantir FDSE day](https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1) names pipelines, access controls, workflow design, and incident response.

The research files do not name structured logs or blast radius as FDE crafts. Teach review of generated code, secrets, and a production path the customer can reverse. Those duties follow from existing-systems hiring pages and from AWS’s requirement that the customer platform team run the system, cited in chapter 8.

## Coding agents

Coding agents are a 2026 production tool. Frequently named tools in the research include Cursor, Claude Code, and Codex. Teach principles. A 2026 tool list is a snapshot. [Anthropic’s candidate guidance](https://www.anthropic.com/candidate-ai-guidance) is the public specimen of remaining able to work without the agent. That guidance is company-wide. [ClickHouse](https://jobs.ashbyhq.com/clickhouse/c90e381e-b407-42c7-ae1b-6d2af457ced9) runs a live SQL session without AI tools. [Provectus](https://jobs.lever.co/provectus/5c0f91d1-9a44-49db-a3a8-248bb0522074) expects AI use in a live building session. Teach both interview rules.

## Tools and eval platforms

Teach principles and a few representative tools. [Snowflake Frontier REQ21507](https://careers.snowflake.com/us/en/job/SNCOUSB9B411187DE248CE92CCD15F7CC20546EXTERNALENUSA276EB40644B43849D9ABAE1C263BAA6/Forward-Deployed-Engineer-Frontier-Engineering) prefers Braintrust, LangSmith, Arize, Weave, and Promptfoo. That post is a Bengaluru and Mumbai seat. Those are eval platforms. They are not FDE benchmarks. See [Braintrust](https://www.braintrust.dev/docs), [LangSmith](https://docs.smith.langchain.com/), and [Promptfoo](https://www.promptfoo.dev/docs/intro/). Keep agent-delivery benchmarks in chapter 7.

## What the learner does

Enter a foreign repo or extract. Record what the system actually does. Ship a production slice against the company’s systems. Remain able to explain the slice without the agent. Write the interfaces the company actually has.
