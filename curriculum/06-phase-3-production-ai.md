# Phase 3. Production AI

**Weeks 13–19. About 90 to 105 hours.**

## Purpose

Teach the AI systems an FDE actually ships in 2026, and the judgment to use less AI when less AI is the right design. Tools will change. The decisions will not.

## Outcomes

- Choose among no-AI, deterministic code, retrieval, workflow, and agent
- Build permission-aware retrieval on messy customer documents
- Build a bounded tool-using agent with a harness, stop conditions, and human approval on writes
- Write an eval suite from production-shaped cases and use it as a release gate
- Defend cost, latency, and failure behaviour to a customer
- Explain model limits without theatre

## Week 13. Models, context, and the adaptation decision

Topics:

- What a model can and cannot be trusted to do
- Tokens, context, caching, structured outputs, fluent failure
- Context engineering: what enters the window, and why less is often more
- Prompt versus long context versus retrieval versus fine-tune
- Model choice on evidence, including open-weights and customer-hosted constraints
- Gayle’s deployment stack: model, actions, knowledge, runtime
- Late-2026 field practice: lab FDEs often prompt and retrieve first, and rarely fine-tune for one customer task. Teach the decision procedure, and teach the disagreement. Databricks posts still list fine-tuning. Air-gapped or latency-bound seats may still adapt open-weight models.

Lab: a model-adaptation memo for a real scenario, with a context budget and a cost estimate. The memo must say why fine-tuning is or is not justified.

## Week 14. Retrieval that survives the customer

Topics:

- Ingestion is the ceiling
- Chunking, including tables and scans
- Hybrid search, reranking, citations, abstention
- Permission-filtered retrieval. The right answer for the wrong reader is a failure
- Freshness and ownership of the pipeline
- When retrieval distracts

Lab: RAG on messy enterprise documents, with citations and a retrieval eval. Include permission-denied cases and unanswerable cases. IIT Delhi’s week-10 mini-capstone is the right shape.

## Week 15. Tools, workflows, and agents

Topics:

- A tool is a typed contract
- Fewer, sharper tools
- Workflow versus agent. Anthropic’s public advice: start with the simplest pattern that works
- The agent loop without a framework, then with a harness
- Stop conditions, budgets, stuck detection, escalation
- Human approval for irreversible writes
- Durable HITL: a workflow that can wait days, survive a crash, and not repeat a side effect
- Classify each action as automatic, human-confirmed, or human-decided
- Databricks four patterns: deterministic control plus agentic reasoning; agentic execution plus deterministic judge; agentic reasoning plus human authority; bounded autonomy. Choose the pattern before choosing the agent
- Skills as packaged procedure. MCP gives access. Skills teach how to use that access for a workflow.
- Start with one loop. Add sub-agents only for a measured reason: context isolation, permission boundary, or parallel throwaway work. Anthropic’s late-2026 field notes say many deployments improved after folding routers and specialists back into one loop.

Lab: a support or operations agent that can answer from documents and take one guarded action.

## Week 16. MCP, identity, and customer systems

Topics:

- MCP as a door to customer systems, not as a fashion
- Tools versus resources
- Act as the user, not as the admin
- Least privilege for agents
- Designing MCP servers around tasks, not around every API endpoint
- Protocol servers as handover artifacts

Lab: wrap a legacy or awkward system behind an MCP server with useful errors and scoped credentials.

## Week 17. Evaluation as specification

Topics:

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
- Eval product names change. The graded skill is the harness, the failure taxonomy, and the release gate. Do not freeze a 2026 vendor list.

Lab: an eval harness that blocks a release when a previously passing case fails.

## Week 18. Guardrails, cost, and observability

Topics:

- Input and output validation
- Prompt injection and tool abuse, taught as defensive design
- PII handling and privacy-aware logs
- Tracing model calls, tool calls, retrievals, cost, latency, and version
- Cost per completed task, not token price. Cache first. Change model last.
- Hard cost ceilings and fallbacks
- The pre-production checklist
- Production bar: one governed route to customer systems, a transcript of every run, and quality evals on realistic data
- Coding agents may write glue. The learner still reads the trace, reviews the diff, and rejects an unauthorized change.

Lab: harden the week-15 agent. Produce a trace a stranger can debug, and a cost note.

## Week 19. Production-AI mini-capstone

Build a customer-style assistant or workflow agent that:

- Uses the customer’s documents or records
- Takes at least one real action through a tool or MCP server
- Filters by permission
- Ships with an eval suite, traces, guardrails, and a cost/latency note
- Includes a written decision: why this design, and what was deliberately not automated

Learners on the agents tangent add multi-agent orchestration or voice. The core capstone stays bounded.

Optional teaching object: one FDE-Gym or Baidu FDE-Bench case. Grade the learner on the constraints, eval, and delivery plan the agent skipped. These benchmarks test agents. They are not studies of the human job. Do not merge scores across the three public objects that share an FDE-Bench name.

## Artifacts

- Adaptation memo
- Retrieval system and retrieval eval
- Bounded agent
- MCP server
- Eval harness and release gate
- Hardened service with traces
- Production-AI capstone repo and defense

## Assessment

- Design judgment: simpler options considered
- Retrieval: permission failures counted as failures
- Agent: unsafe writes blocked; loops bounded
- Evals: cases look like production; a regression is caught
- Defense: the learner can explain a failure from a trace

## Assigned reading

- Anthropic, Building effective agents, and the Notes from the Field playbook
- Anthropic infrastructure note
- Databricks, four architecture patterns. Choose the pattern before the agent
- OpenAI Jarvis, evals as the production bar
- Husain, evals writing
- Gayle, deployment stack chapter, early release
- IIT Hyderabad session list, used as a depth menu for the agents tangent
- Farooq playbook chapters on harness, RAG, evals, used as technical depth, not as the engagement method
- Kleppmann and Riccomini, selected DDIA chapters on nonfunctional requirements and distributed-systems trouble
- Lakhera and Kodenkiri, only as optional Kubernetes or cloud-lab refreshers. They are not the engagement method

## What this phase refuses

- A frozen 2026 framework list as the syllabus
- Multi-agent systems as the default
- Fine-tuning as a rite of passage
- Demo accuracy as proof

## Sources

[`18-references.md`](18-references.md) R5, R12, R13, R21, R30, R31, R42, U3, B2, B15, P11. R42 is a 2024 essay. Teach the decision rules. Do not freeze its tool list.
