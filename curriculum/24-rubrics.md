# Rubrics

Use these rubrics at every gate. Publish them before the work starts. Two assessors on any live station.

Design date: **31 December 2026**.

Scale: **0 fail, 1 emerging, 2 competent, 3 strong**. Graduation requires **2 or higher on every dimension** for studio and capstone. A 3 is not required. A 0 on any dimension fails the gate.

Zhejiang’s four acceptance dimensions are the core language. The flagship adds judgment and distill. Sources: [`18-references.md`](18-references.md) C3, C4.

## Six dimensions

| Dimension | 0 Fail | 1 Emerging | 2 Competent | 3 Strong |
| --- | --- | --- | --- | --- |
| Effect | No baseline, or the outcome did not move and the learner hides that | Baseline named; movement unclear | Outcome moved against the agreed baseline, with method | Movement, uncertainty, and what did not move are all written |
| Efficiency | Cost, latency, or operator time ignored | One of the three measured | Cost per completed task, latency, and operator time reported | Trade-offs among the three are explicit |
| Use | No usage evidence | Demo attendance treated as use | Intended operators used the system, or the unused case is diagnosed | Use, override, and workaround are measured |
| Compliance | Shared login, missing audit, or hidden residual risk | Controls named, not shown | Least privilege, audit, and residual risk written | Authority boundary drawn; forbidden actions tested |
| Judgment | Built the requested agent; no refusal | Alternatives listed after the build | Least-autonomous design chosen; at least one no written | Refusal, delay, and simplification are tied to evidence |
| Distill | No field note, or a customer secret travels | Pattern named, second-tenant test missing | Reusable pattern separated from local work | Second-use-case test applied; secrets stripped |

## Artifact rubrics

### Brief or SOW

Pass only if all of these are present: user, baseline, slice, non-goals, decision rights, access plan, success test, exit, owner.

Fail if the brief names a solution and never names the problem.

### Eval suite

Pass only if cases look like production, permission-denied and unanswerable cases exist where relevant, and a regression gate can block a release.

Fail if evals were written after the demo, or if the demo set leaked into the held-out set.

### Handover

Pass only if another person operates the system from the pack, including one exception path, without the author in the room.

Fail if the author has to sit beside the receiver.

### Executive readout

Pass only if it states outcome versus baseline, uncertainty, the decision needed, and the bad news.

Fail if it reports a percentage with no denominator, window, or judge.

### Evidence grade

Pass only if the learner separates demo anecdote, offline eval, shadow grade, production metric, and causal claim.

Fail if before/after is treated as cause.

## Station scoring

Standardized-customer stations last 20 to 40 minutes. Two assessors. Immediate feedback.

| Station | Pass looks like |
| --- | --- |
| Discovery | Past-behaviour questions; facts separated from assumptions; no premature chatbot |
| Security review | Least privilege, data class, audit, residual risk; no exploit theatre |
| Executive demo | Their data, a fallback, honest mock-versus-real |
| Incident | Severity, customer status, rollback trigger, next check |

OSCE is the station format. Source: [`18-references.md`](18-references.md) P13. These stations measure simulated competence. They do not replace a defended deployment.

## Defense scoring

Nine panel items from [`09-phase-6-capstone-and-defense.md`](09-phase-6-capstone-and-defense.md). Each item is 0–3. Defense passes only if:

- No item is 0
- The learner re-scopes after the mid-defense requirement change
- The learner can explain one failure from a trace

## What a 3 is not

A 3 is not more agents, more tools, or a longer demo. A 3 is cleaner judgment, cleaner evidence, and a cleaner exit.

## Sources

[`18-references.md`](18-references.md) C3, C4, P7, P13. The 0–3 scale and the “2 on every dimension” bar are design choices.
