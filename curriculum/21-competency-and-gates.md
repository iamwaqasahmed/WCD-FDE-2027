# Competency map and gates

This file maps the graduate standard onto weeks, artifacts, and fail conditions. It is the instructor’s control panel.

Design date: **31 December 2026**.

The four-part job test is in [`00-what-the-course-must-produce.md`](00-what-the-course-must-produce.md). CSIA 5D is a cross-check, not the syllabus. Sources: [`18-references.md`](18-references.md) C1, C2.

## Why gates exist

A 36-week program that cannot stop a weak learner before a customer studio will hurt the customer and cheapen the certificate. Gates are the mechanism. Attendance is not a gate.

Miller’s ladder is the assessment map: knows, knows how, shows how, does. Source: [`18-references.md`](18-references.md) P7. Early weeks test knows and knows how. Studio and capstone test shows how and does.

## Competencies

| ID | Competency | First taught | Proved by | Fail if |
| --- | --- | --- | --- | --- |
| C1 | Job test and posting literacy | Week 1 | Three-posting classification | Title treated as the job |
| C2 | Production craft in a foreign system | Week 3 | Inherited service plus bug walkthrough | Rewrite on day one; no tests |
| C3 | Enterprise integration | Week 4 | API/webhook lab | Silent retry; no idempotency |
| C4 | Discovery | Weeks 5 and 7 | Workflow map, recap | Sponsor-only interview; request taken as the problem |
| C5 | Access politics | Week 8 | Access plan after a simulated no | Promise of standing admin access |
| C6 | Hostile data | Week 9 | Reconciliation note | Silent dropped rows |
| C7 | Identity and integration design | Week 10 | Design with audit trail | Shared vendor login |
| C8 | Scoping and refusal | Week 11 | Brief with non-goals | Build starts with no baseline |
| C9 | Least-autonomous design | Week 13 | Adaptation memo | Fine-tune as default |
| C10 | Permissioned retrieval | Week 14 | RAG plus permission-denied eval | Right answer to the wrong reader |
| C11 | Bounded agents | Weeks 15–16 | Guarded agent and MCP server | Write with no human approval |
| C12 | Evals as specification | Week 17 | Release gate | Evals written after the demo |
| C13 | Cost, traces, guardrails | Week 18 | Trace a stranger can debug | Token price as the cost story |
| C14 | Constrained deploy | Week 20 | Deployment package | Laptop demo accepted as deploy |
| C15 | Security and contracts | Week 21 | Review note and IP redline | Residual risk hidden |
| C16 | Shadow, ship, Day-2 | Week 22 | Ship decision and Day-2 note | Deploy screenshot as operations |
| C17 | Adoption and ethics | Week 23 | Training plan, refusal, selection memo | Deflection reported as resolution |
| C18 | Cold handover | Week 24 | Another learner operates the system | Only the author can run it |
| C19 | Distill | Week 25 | Field note and FDE brain entry | Customer secret in the pattern |
| C20 | Full engagement | Weeks 26–32 | Studio pack | Demo with no evals or no handover |
| C21 | Independent repeat | Weeks 33–36 | Capstone and live defense | Cannot explain a failure from a trace |
| C22 | Evidence grading | Weeks 2 and 6 | NHS pack and MIT 95% label | Vendor percentage recited as fact |

## Gate calendar

| Gate | Week | What must be true | If failed |
| --- | --- | --- | --- |
| G0 Diagnostic | 1 | Engineering bar passed, or bridge assigned | Bridge, or not admitted to customer work |
| G1 Production | 3 | Inherited service ships; learner can debug foreign code | Repeat the lab. No customer studio |
| G2 Foundations | 6 | Mini-capstone works; NHS or equivalent claim graded | Repeat. No Phase 2 capstone |
| G3 Field craft | 12 | Brief has baseline, non-goals, access plan; proceed / delay / refuse written | No Phase 3 build on that brief |
| G4 Production AI | 19 | Eval suite exists; permission failures counted; design choice defended | No Phase 4 deploy |
| G5 Delivery | 25 | Another learner operates the system; field note has no customer secret | No studio lead role |
| G6 Studio | 32 | Team and individual both pass; cold handover works | No capstone |
| G7 Capstone | 35 | New brief; handover pack complete | No defense |
| G8 Defense | 36 | Panel pass, including mid-defense re-scope | Participated, not Defended |

A learner may repeat a gate once. A second fail on G6, G7, or G8 is a fail of the Defended tier.

## CSIA 5D cross-check

| 5D | Flagship weeks | What the flagship adds |
| --- | --- | --- |
| Discover | 5, 7, 8, 26, 33 | Access politics and the simulated no |
| Design | 11, 13, 17 | Least-autonomous design; evals before demo |
| Deliver | 14–22, 28–30 | Permissioned retrieval; constrained deploy; shadow |
| Distill | 25, 32, 35 | Friday fold-back; customer secrets do not travel |
| Drive | 23, 24, 31 | Adoption, ethics refusal, cold handover, Day-2 |

CSIA’s business-result test and Zhejiang’s effect, efficiency, use, and compliance are the acceptance language. The flagship adds judgment and distill. Sources: [`18-references.md`](18-references.md) C2, C3, C4.

## What this map does not claim

- That a gate score predicts hiring
- That CSIA or Zhejiang is a licence
- That a simulated studio is live customer work

## Sources

[`18-references.md`](18-references.md) C1–C4, P7, R12, R16. Gate weeks and repeat rules are design choices.
