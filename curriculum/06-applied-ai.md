# 6. Applied AI on the customer’s data

If the brief needs a model, the build has to respect production properties the demo hides. Model skill is necessary. Access, entitlements, and adoption still decide whether the system holds.

The applied-AI cluster, entitlements, and human playbooks versus cookbooks live in [research/03](../research/03-the-work.md).

## Why this is taught

[CSIA’s draft](https://www.csia.org.cn/files/2026/12/571971c6f9ea40fba1aa278710b01ed3.pdf) lists six knowledge areas, including model limits, enterprise integration, data and knowledge governance, and compliance. That draft is a group-standard consultation text. The research files record those knowledge areas. They do not restate subsection labels such as D1.3. [Siegel](https://techcrunch.com/2026/07/15/anthropic-blackstone-bet-the-next-trillion-dollar-ai-business-is-implementation-not-models/): model selection is one ingredient; most of the calories are elsewhere. A notebook demo hides the properties that break in production. [Anthropic’s infrastructure note](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build): of 15 FDEs asked about recent deployments, 14 said the needed infrastructure was not in place when work began. [Zhong](https://cresta.com/blog/building-a-world-class-fde-team): customers pay for the distance between the demo and production. [Ganesh](https://latent.space/p/forward-deployed-engineer-best-practices/) is the production-data specimen.

[Research/03](../research/03-the-work.md) names the applied-AI cluster: LLM APIs, RAG, agents, tool calling, MCP, evals, tracing, guardrails, cost, and latency.

## Retrieval and entitlements

2026 FDE posts name RAG. [Google Cloud GenAI FDE III](https://www.google.com/about/careers/applications/jobs/results/127965694384841414-forward-deployed-engineer-iii-generative-ai-google-cloud) names RAG and vector pipelines, and prefers multi-agent frameworks. [AWS FDE](https://www.amazon.jobs/en/jobs/10618370/forward-deployed-engineer-aws-forward-deployed-engineering) names RAG and agent tooling. [Hippocratic AI FDE](https://jobs.ashbyhq.com/Hippocratic%20AI/9b5f6c02-2e3a-4b74-9416-2a59a598b84b) is a later healthcare specimen. The research files do not inventory chunking, hybrid search, reranking, citations, abstention, or freshness as named FDE duties. Teach RAG as a named 2026 skill. Teach the finance company’s documents as the retrieval corpus.

Access control is part of retrieval. The right answer shown to the wrong reader is a fail. [Anthropic’s playbook](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) treats entitlements as what the agent may read or write. [AWS](https://aws.amazon.com/ai/forward-deployed-engineering/) says every agent has its own identity and permissions. [Google Data Cloud FDE](https://www.google.com/about/careers/applications/jobs/results/140180561342669510-forward-deployed-engineer-iii-data-cloud-google-cloud) names access controls that let custom agents act on trusted data. Permission-denied and unanswerable cases belong in the eval suite in chapter 7. Those two case types are course design. The research files support entitlements and agent identity. They do not name those two case types.

## Bounded agents

Agents stay bounded. Human approval on writes. [Coinbase Finance FDE](https://www.coinbase.com/careers/positions/8072932) names SOX, segregation of duties, and human-in-the-loop. [AWS](https://aws.amazon.com/ai/forward-deployed-engineering/) names agent identity and permissions. [Ding and Zhan](https://aclanthology.org/2026.emnlp-industry.52/) seat an agent in an FDE post-training role; that paper is not an occupation study. Skills as procedure, MCP as access: [Anthropic’s FDE post](https://job-boards.greenhouse.io/anthropic/jobs/5302966008) names MCP servers, sub-agents, and agent skills. [The Trade Desk](https://careers.thetradedesk.com/jobs/5297279007/sr-forward-deployed-engineer) is a further MCP specimen. The “skills as procedure, MCP as access” gloss is course teaching on top of those posts.

Multi-agent only when evals justify the cost. Google’s GenAI post prefers multi-agent frameworks. Cost-justified multi-agent is a course rule drawn from evals as specification.

Human–AI duty split: automatic, human-confirmed, or human-decided. Coinbase is the public specimen of human-in-the-loop and segregation of duties. CSIA’s draft names business results, adoption, and continued operation. Do not cite subsection IDs the research files never recorded.

Unbounded loops and admin credentials are how customer systems get hurt. Least privilege is in chapter 4: [NIST SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final). [SOX 404](https://uscode.house.gov/us/usc/t15/s7262/) applies if the workflow changes a financially relevant system.

## Cost, latency, and traces

Operate on cost and latency. [Research/03](../research/03-the-work.md) names both as applied-AI skills. [Baseten](https://www.baseten.co/blog/what-i-learned-as-a-forward-deployed-engineer-working-at-an-ai-startup/) describes cold-start caching and side-by-side benchmarking. That account is one startup’s split. The research files do not name “cost per completed task” or “cost per case” as the playbook metric. A stranger should be able to debug from the trace. Tracing is named in the applied-AI cluster. [Husain](https://hamel.dev/blog/posts/evals/index.html) is the practical source for error analysis on production traces.

The research files do not name structured outputs as an FDE duty. Model choice on evidence follows Siegel: selection is one ingredient.

[Palantir AI FDE](https://www.palantir.com/docs/foundry/ai-fde/overview) is a Foundry agent product. [Notes from the Field](https://claude.com/resources/collections/notes-from-the-field) are human FDE playbooks. Keep those objects separate.

## What the learner does

If the brief needs a model, ship the smallest system that hits the bar. Record entitlements. Record the human–AI duty split. Record cost and latency. Leave a trace another engineer can read.
