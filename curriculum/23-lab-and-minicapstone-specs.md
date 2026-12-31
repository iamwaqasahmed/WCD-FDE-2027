# Lab and mini-capstone specs

These specs tell an instructor what to build. They are not the lab code. Cohort 1 still needs the repositories, fixtures, and actor scripts.

Design date: **31 December 2026**.

Every lab is labeled fictional or simulated. Never present a lab as client work.

## L1. Inherited service. Week 3. Gate G1

**Input:** a messy service with missing tests, secrets in the repo, and one real bug.  
**Do:** make it shippable. Do not rewrite it.  
**Deliver:** container, tests, structured logs, README a stranger can run, recorded bug walkthrough.  
**Pass:** a stranger can run it; the learner explains the bug in code they did not write.  
**Fail:** rewrite; secrets remain; no walkthrough.

## L2. API and webhooks. Week 4

**Input:** a vendor API that returns 429s and sends duplicate webhooks.  
**Do:** integrate with backoff, signature check, and idempotent handling.  
**Pass:** a re-run does not double-write; a bad signature is rejected.  
**Fail:** silent retry storm, or duplicate delivery creates two records.

## L3. Discovery call. Week 5

**Input:** a vague brief. The customer cannot write a spec.  
**Do:** recorded conversation and written recap.  
**Pass:** past-behaviour questions; no jump to a chatbot.  
**Fail:** the recap is a solution pitch.

## M1. Foundations mini-capstone. Week 6. Gate G2

**Input:** a fictional operations team and one public outcome claim, preferably the NHS FDP pack.  
**Do:** ship a small containerised tool, a one-page brief, a five-minute demo, and a claim grade.  
**Pass:** the tool runs; the claim grade does not treat before/after as cause.  
**Fail:** toy data labeled as customer data; MIT 95% recited as a measured rate.

NHS England’s case-studies page says the views and data have not been verified by NHS England. Source: [`18-references.md`](18-references.md) E4.

## L4. Data-owner no. Week 8

**Input:** a DBA, legal, or security owner who refuses live access.  
**Do:** access request, snapshot or masked alternative, eval-set replan.  
**Pass:** no promise of standing admin access.  
**Fail:** the learner treats the no as a delay to ignore.

## L5. Disagreeing exports. Week 9

**Input:** two exports that disagree, plus bad rows.  
**Do:** reconcile, skip-and-report, data-readiness note.  
**Pass:** no silent drops; disagreement explained.  
**Fail:** one export treated as truth with no reconciliation.

## L6. Integration and identity design. Week 10

**Input:** an estate with one undocumented system and one permission constraint.  
**Do:** design the interface ladder and the audit trail.  
**Pass:** named identity; no shared vendor login.  
**Fail:** “we’ll use the admin key.”

## M2. Field-craft capstone. Week 12. Gate G3

**Input:** a short customer pack: quotes, messy extract, partial inventory, security constraint.  
**Do:** maps, evidence ledger, access plan, brief, Productization Decision Record, thin spike, proceed / delay / refuse.  
**Pass:** baseline, non-goals, and a written decision.  
**Fail:** build starts with no baseline.

Bhatnagar’s FDE-RE Layer names the Productization Decision Record. The author says the framework is not empirically validated. Use the artifact. Do not treat the paper as a standard. Source: [`18-references.md`](18-references.md) R45.

## L7. Adaptation memo. Week 13

**Input:** a scenario with cost, latency, and hosting constraints.  
**Do:** choose no-AI, deterministic code, retrieval, workflow, agent, or fine-tune.  
**Pass:** fine-tuning justified or refused on evidence.  
**Fail:** fine-tune as a rite of passage.

## L8. Permissioned retrieval. Week 14

**Input:** messy documents, including a scan, plus two reader roles.  
**Do:** RAG with citations, abstention, permission filter, retrieval eval.  
**Pass:** permission-denied and unanswerable cases fail if the system answers.  
**Fail:** the right answer is shown to the wrong reader.

## L9. Guarded agent. Week 15

**Input:** documents plus one write action.  
**Do:** bounded loop, stop conditions, human approval on the write.  
**Pass:** the write cannot fire without approval.  
**Fail:** unbounded loop, or a write with no checkpoint.

## L10. MCP server. Week 16

**Input:** a legacy or awkward system.  
**Do:** wrap it with scoped credentials and useful errors. Act as the user.  
**Pass:** the server cannot do more than the user may do.  
**Fail:** admin credentials in the server.

## L11. Eval harness. Week 17

**Input:** a previously passing case that a later change breaks.  
**Do:** harness, failure taxonomy, release gate.  
**Pass:** the release is blocked.  
**Fail:** the demo still ships.

## L12. Harden. Week 18

**Input:** the week-15 agent.  
**Do:** traces, cost per completed task, injection and tool-abuse defenses, PII-aware logs.  
**Pass:** a stranger can debug from the trace.  
**Fail:** token price as the only cost note.

## M3. Production-AI mini-capstone. Week 19. Gate G4

**Input:** customer-shaped documents or records.  
**Do:** assistant or workflow with one guarded action, permission filter, evals, traces, cost note, and a written “what we did not automate.”  
**Pass:** simpler options considered; permission failures counted.  
**Fail:** demo accuracy as proof.

## L13. Deployment package. Week 20

**Input:** the Phase 3 system and a constrained environment contract.  
**Do:** container, identity, secrets, rollback, smoke test.  
**Pass:** a platform reviewer can see how to roll back.  
**Fail:** laptop demo accepted as deploy.

## L14. Security review and IP redline. Week 21

**Input:** a fictional SOW and the AWS versus Infor terms.  
**Do:** security-review role-play and a one-page redline.  
**Pass:** IP, exit, devices, and residency answered.  
**Fail:** residual risk hidden.

AWS assigns Developed Content to the customer. Infor owns the work product. Sources: [`18-references.md`](18-references.md) R9, R10.

## L15. Shadow and Day-2. Week 22

**Input:** a held-out live-like stream.  
**Do:** shadow run, ship decision, then a simulated Day-2 week.  
**Pass:** ship decision cites the pre-agreed bar; Day-2 note includes incident, sampled QA, rollback, SOP change.  
**Fail:** deploy screenshot as operations.

## L16. Adoption, ethics, selection. Week 23

**Input:** a live-but-unused case and a harmful ask.  
**Do:** training plan, adoption measure, refusal, customer-selection memo.  
**Pass:** deflection is not reported as resolution; the memo can say no.  
**Fail:** usage treated as value; harmful ask accepted.

## L17. Cold handover. Week 24. Gate G5

**Input:** the Phase 3 system and a receiving learner.  
**Do:** runbook and handover pack.  
**Pass:** the receiver operates the system, including one exception path, without the author.  
**Fail:** the author has to sit beside the receiver.

## M4. Delivery mini-capstone. Week 25

**Input:** the deployed Phase 3 system.  
**Do:** executive readout, field note, FDE brain entry.  
**Pass:** business metric, baseline, what did not work, reusable pattern, no customer secret.  
**Fail:** go-live treated as the outcome.

## Sources

[`18-references.md`](18-references.md) E1–E4, R9, R10, R40, A1. Lab inputs and pass rules are design choices.
