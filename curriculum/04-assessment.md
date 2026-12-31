# Assessment

This file is the assessment system: purpose, grade weights, hiring exercises, competencies, gates, diagnostic stations, lab specs, rubrics, artifacts, and graduation rules.

## What assessment is for

Employers hire people who can decompose a mess, work in a foreign system, talk to a customer, and prove a system works. The assessment battery copies that.

Vendor certificates and council exams can sit beside the program as optional literacy. The graduation standard is a defended deployment. Reading the book or watching the videos is required and is not graduation. Finishing a simulation story by chatting is not graduation. Delivery: [`02-delivery.md`](02-delivery.md).

## Grade weights

| Component | Weight |
| --- | --- |
| Phase labs and mini-capstones | 20% |
| Studio engagement | 40% |
| Capstone and live defense | 40% |

Phase 0 is routing.

Formative practicals run every two or three weeks: 20 to 40 minute stations for discovery, security review, executive demo, and incident. Two assessors. Rubric published in advance.

Work-sample assessment belongs at exit. [Schmidt and Hunter’s 1998 meta-analysis](https://doi.org/10.1037/0033-2909.124.2.262) found work-sample tests among the stronger predictors of job performance. That paper is not an FDE study. The flagship uses it as assessment design. Situational-judgment items can help the diagnostic.

Miller’s ladder: knows, knows how, shows how, does. [Miller, 1990](https://doi.org/10.1097/00001888-199009000-00045). Early weeks test knows and knows how. Studio and capstone test shows how and does.

## The hiring and judgment drills

These run as drills in Phases 1, 2, and 6, and again in the hiring pack.

1. **Decomposition.** A vague operational problem. Produce a v0, alternatives, and a first slice. [Palantir](https://www.palantir.com/careers/getting-hired/navigating-open-ended-questions/): deliver a functioning idea first, then expand.
2. **Foreign system.** An unfamiliar repo or API. Make it work. Explain what you learned. [Palantir existing systems](https://www.palantir.com/careers/getting-hired/working-inside-existing-systems/).
3. **Customer role-play.** A sponsor with a solution, an operator with the real workflow, and a blocker. Write the recap. In the simulation, the counterparts are role agents. The learner leads the interview. The recap is still graded by a human.
4. **Eval design.** Given a proposed AI feature, write the acceptance bar, the golden-set plan, and the critical errors.
5. **Handover.** Another person operates the system from the pack, including one exception path. Required for graduation.

Judgment drills, run in Phases 2, 4, and 6:

6. **Scoping oral.** A Friday-night urgent request or a staff-augmentation ask. Grade the questions, the workaround, and the refusal.
7. **Problem SOW.** Define the problem, metrics, non-goals, decision rights, and exit. Mid-engagement, inject a better solution path. Grade whether the learner can change the build without losing the problem.
8. **Adoption incident.** The system is live and unused. Grade the diagnosis and the next two weeks of action.
9. **Executive readout.** Ten minutes. Outcome versus baseline, uncertainty, decision needed, bad news included.
10. **Productization review.** After two engagements, say what should become product and what should stay local.
11. **Day-2 operations.** After go-live, run a simulated week: incident, sampled QA, rollback trigger, SOP change.
12. **Ethics refusal.** A harmful customer ask, or pressure to report a flattering metric. Grade the refusal and the honest alternative.
13. **Evidence grade.** Given a claimed outcome, write the denominator, window, judge, and what the claim does not prove.
14. **NHS FDP pack.** Grade five public claims. Treat before/after as association unless a causal design is shown.
15. **Contract redline.** AWS versus Infor IP, knowledge transfer, exit, devices, residency.
16. **Customer-selection memo.** A go / no-go that can refuse a customer, a data use, or a workflow.
17. **Posting classification.** Three live posts. Apply the three filters. Name washing, quota, billable, or title-collision signals.

## Artifact pack

Every graduate’s portfolio contains:

| Artifact | What it proves |
| --- | --- |
| Qualification memo and fit diagnostic | The learner can decide whether this is FDE work |
| Discovery pack | The learner can find the real work |
| Brief or SOW | The learner can scope and say no |
| Working-team roster | The learner can name who will operate the system |
| Productization Decision Record | The learner can separate local work from reusable work |
| Requirement-drift log | The learner can record how the problem changed |
| Acceptance case | The learner can sign off on operational evidence |
| Production slice | The learner can ship |
| Eval suite | The learner can prove and regress |
| Security and governance note | The learner can survive review |
| Authority-boundary diagram | The learner can say what the agent may do |
| Runbook and handover pack | The learner can leave |
| Executive readout | The learner can talk to a sponsor |
| Field note | The learner can distill |
| FDE brain entry | The learner can turn a question into a lesson and a playbook |
| Posting classification | The learner can tell a builder seat from a rename |
| Case-study critique | The learner can grade evidence |
| NHS FDP claim grade | The learner can grade a public procurement |
| Contract redline | The learner can read IP, exit, devices, and residency |
| Customer-selection memo | The learner can refuse a customer, a data use, or a workflow |
| Failed-engagement postmortem | The learner can report a deployment that did not work |
| Day-2 operations note | The learner can own the system after go-live |
| Defense recording or panel score | The learner can stand behind the work |
| Fit diagnostic or no-go matrix | The learner can decide when FDE is the wrong motion |
| One-page product thesis | The learner can state the product implication of the engagement |
| Expert-review page | Case, agent answer, expected answer, transcript |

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
| C20 | Full engagement | Weeks 26–32 | Studio engagement | Demo with no evals or no handover |
| C21 | Finish and defend | Weeks 33–36 | Capstone and live defense | Cannot explain a failure from a trace |
| C22 | Evidence grading | Weeks 2 and 6 | NHS pack and MIT 95% label | Vendor percentage recited as fact |

## Gate calendar

A 36-week program that cannot stop a weak learner before a customer studio will hurt the customer and cheapen the certificate. Gates are the mechanism. Attendance is a participation record.

| Gate | Week | What must be true | If failed |
| --- | --- | --- | --- |
| G0 Diagnostic | 1 | Engineering bar passed, or bridge assigned | Bridge, or not admitted to customer work |
| G1 Production | 3 | Inherited service ships; learner can debug foreign code | Repeat the lab. No customer studio |
| G2 Foundations | 6 | Mini-capstone works; NHS or equivalent claim graded | Repeat. No Phase 2 capstone |
| G3 Field craft | 12 | Brief has baseline, non-goals, access plan; proceed / delay / refuse written | No Phase 3 build on that brief |
| G4 Production AI | 19 | Eval suite exists; permission failures counted; design choice defended | No Phase 4 deploy |
| G5 Delivery | 25 | Another learner operates the system; field note has no customer secret | No studio lead role |
| G6 Studio | 32 | Team and individual both pass; cold handover works | No capstone |
| G7 Capstone | 35 | Same finance engagement finished; handover pack complete | No defense |
| G8 Defense | 36 | Panel pass, including mid-defense re-scope | Participated |

A learner may repeat a gate once. A second fail on G6, G7, or G8 is a fail of the Defended tier.

## CSIA 5D cross-check

| 5D | Flagship weeks | What the flagship adds |
| --- | --- | --- |
| Discover | 5, 7, 8, 26, 33 | Access politics and the simulated no |
| Design | 11, 13, 17 | Least-autonomous design; evals before demo |
| Deliver | 14–22, 28–30 | Permissioned retrieval; constrained deploy; shadow |
| Distill | 25, 32, 35 | Friday fold-back; customer secrets stay local |
| Drive | 23, 24, 31 | Adoption, ethics refusal, cold handover, Day-2 |

CSIA’s business-result test and Zhejiang’s effect, efficiency, use, and compliance are the acceptance language. The flagship adds judgment and distill. Sources: [CSIA draft](https://www.csia.org.cn/files/2026/12/571971c6f9ea40fba1aa278710b01ed3.pdf); [Zhejiang Daily report](https://zjrb.zjol.com.cn/html/2026-12/20/content_3955603.htm?div=-1).

This map does not claim that a gate score predicts hiring, that CSIA or Zhejiang is a licence, or that a simulated studio is live customer work.

## Diagnostic stations

Week 1. About 12 hours. These stations route.

Admission is a work sample. Schmidt and Hunter support work samples and structured interviews as stronger screens than weaker methods.

### Rules

- A learner who fails the engineering bar goes to the bridge. They do not enter a customer studio.
- The diagnostic does not rank learners for prestige.
- Coding agents may be used only if the station says so. The learner must still explain the work.
- Every station is labeled as a diagnostic.

### Station D1. Foreign service

**Time:** 45 minutes.  
**Material:** a small service the learner did not write, with incomplete docs and one failing test.  
**Task:** make the failing path work. Keep the existing service.  
**Pass:** the test passes; the learner can say what was wrong and what they refused to change.  
**Fail:** rewrite from scratch, or cannot explain the bug.

### Station D2. Messy SQL and permission

**Time:** 30 minutes.  
**Material:** two disagreeing extracts and a note that the learner may not see a restricted column.  
**Task:** write the query, reconcile the disagreement, and state the permission constraint.  
**Pass:** no silent drop; the restricted column is not queried.  
**Fail:** a join that invents rows, or a query that ignores the permission note.

### Station D3. Tiny eval

**Time:** 30 minutes.  
**Material:** a five-case set, including one unanswerable case and one permission-denied case.  
**Task:** run or specify the eval, mark pass/fail, and say what the set does not prove.  
**Pass:** unanswerable and permission-denied cases are treated as failures if the system answers anyway.  
**Fail:** a fluent wrong answer is marked pass.

### Station D4. Decomposition

**Time:** 25 minutes.  
**Material:** a vague operational prompt. Example: “claims take too long.”  
**Task:** produce a v0, two alternatives, and a first slice.  
**Pass:** a functioning idea first, then expansion.  
**Fail:** a tool list with no user and no baseline.

### Station D5. Discovery conversation

**Time:** 20 minutes plus a one-page brief.  
**Material:** a sponsor who names a solution. An operator note the sponsor has not read.  
**Task:** run the conversation. Write the brief.  
**Pass:** past-behaviour questions; facts separated from assumptions; problem named before solution.  
**Fail:** the brief repeats the sponsor’s solution.

### Station D6. Structured interview

**Time:** 20 minutes.  
**Task:** drive, ownership, a failure, a time they taught someone.  
**Pass:** specific stories.  
**Fail:** cannot name a failure, or claims they have never needed to teach.

[Ramp’s public hiring essay](https://engineering.ramp.com/post/forward-deployed-engineering) treats drive as the strongest predictor and technical skill as a bar to pass. Use that as a hiring analogue.

### Routing

| Result | Route |
| --- | --- |
| D1 or D2 fail | Bridge. Extra Phase 1 labs. No customer studio until G1 passes |
| D3 fail, D1 and D2 pass | Core, with extra Phase 3 time. Agents tangent may wait |
| D4 or D5 fail, engineering pass | Core, with extra discovery studios |
| D5 strong, D1 weak | Switcher path. Extra production craft |
| All pass | Core |

### Scorecard

Record station, pass/fail, one sentence of evidence, and the route. Do not publish a league table.

## Lab and mini-capstone specs

These specs tell an instructor what to build. They are not the lab code. Cohort 1 still needs the repositories, fixtures, and actor scripts.

Every lab is labeled fictional or simulated.

### L1. Inherited service. Week 3. Gate G1

**Input:** a messy service with missing tests, secrets in the repo, and one real bug.  
**Do:** make it shippable. Keep the existing service.  
**Deliver:** container, tests, structured logs, README a stranger can run, recorded bug walkthrough.  
**Pass:** a stranger can run it; the learner explains the bug in code they did not write.  
**Fail:** rewrite; secrets remain; no walkthrough.

### L2. API and webhooks. Week 4

**Input:** a vendor API that returns 429s and sends duplicate webhooks.  
**Do:** integrate with backoff, signature check, and idempotent handling.  
**Pass:** a re-run does not double-write; a bad signature is rejected.  
**Fail:** silent retry storm, or duplicate delivery creates two records.

### L3. Discovery call. Week 5

**Input:** the finance sponsor’s incomplete request. The customer cannot write a spec.  
**Do:** recorded conversation and written recap.  
**Pass:** past-behaviour questions; problem named before solution.  
**Fail:** the recap is a solution pitch.

### M1. Foundations mini-capstone. Week 6. Gate G2

**Input:** the finance company and one public outcome claim, preferably the NHS FDP pack.  
**Do:** ship a small containerised tool, a one-page brief, a five-minute demo, and a claim grade.  
**Pass:** the tool runs; the claim grade treats before/after as association unless a causal design is shown.  
**Fail:** toy data labeled as customer data; MIT 95% recited as a measured rate.

NHS England’s case-studies page says the views and data have not been verified by NHS England. [Case studies](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/impact/case-studies/).

### L4. Data-owner no. Week 8

**Input:** a DBA, legal, or security owner who refuses live access.  
**Do:** access request, snapshot or masked alternative, eval-set replan.  
**Pass:** no promise of standing admin access.  
**Fail:** the learner treats the no as a delay to ignore.

### L5. Disagreeing exports. Week 9

**Input:** two exports that disagree, plus bad rows.  
**Do:** reconcile, skip-and-report, data-readiness note.  
**Pass:** no silent drops; disagreement explained.  
**Fail:** one export treated as truth with no reconciliation.

### L6. Integration and identity design. Week 10

**Input:** an estate with one undocumented system and one permission constraint.  
**Do:** design the interface ladder and the audit trail.  
**Pass:** named identity; named accounts.  
**Fail:** “we’ll use the admin key.”

### M2. Field-craft capstone. Week 12. Gate G3

**Input:** the finance company’s materials so far: quotes, messy extract, partial inventory, security constraint.  
**Do:** maps, evidence ledger, access plan, brief, Productization Decision Record, thin spike, proceed / delay / refuse.  
**Pass:** baseline, non-goals, and a written decision.  
**Fail:** build starts with no baseline.

Bhatnagar’s FDE-RE Layer names the Productization Decision Record. The author says the framework is not empirically validated. [DOI](https://doi.org/10.1109/RE68928.2026.00035).

### L7. Adaptation memo. Week 13

**Input:** a scenario with cost, latency, and hosting constraints.  
**Do:** choose no-AI, deterministic code, retrieval, workflow, agent, or fine-tune.  
**Pass:** fine-tuning justified or refused on evidence.  
**Fail:** fine-tune as a rite of passage.

### L8. Permissioned retrieval. Week 14

**Input:** messy documents, including a scan, plus two reader roles.  
**Do:** RAG with citations, abstention, permission filter, retrieval eval.  
**Pass:** permission-denied and unanswerable cases fail if the system answers.  
**Fail:** the right answer is shown to the wrong reader.

### L9. Guarded agent. Week 15

**Input:** documents plus one write action.  
**Do:** bounded loop, stop conditions, human approval on the write.  
**Pass:** the write cannot fire without approval.  
**Fail:** unbounded loop, or a write with no checkpoint.

### L10. MCP server. Week 16

**Input:** a legacy or awkward system.  
**Do:** wrap it with scoped credentials and useful errors. Act as the user.  
**Pass:** the server cannot do more than the user may do.  
**Fail:** admin credentials in the server.

### L11. Eval harness. Week 17

**Input:** a previously passing case that a later change breaks.  
**Do:** harness, failure taxonomy, release gate.  
**Pass:** the release is blocked.  
**Fail:** the demo still ships.

### L12. Harden. Week 18

**Input:** the week-15 agent.  
**Do:** traces, cost per completed task, injection and tool-abuse defenses, PII-aware logs.  
**Pass:** a stranger can debug from the trace.  
**Fail:** token price as the only cost note.

### M3. Production-AI mini-capstone. Week 19. Gate G4

**Input:** customer-shaped documents or records.  
**Do:** assistant or workflow with one guarded action, permission filter, evals, traces, cost note, and a written “what we did not automate.”  
**Pass:** simpler options considered; permission failures counted.  
**Fail:** demo accuracy as proof.

### L13. Deployment package. Week 20

**Input:** the Phase 3 system and a constrained environment contract.  
**Do:** container, identity, secrets, rollback, smoke test.  
**Pass:** a platform reviewer can see how to roll back.  
**Fail:** laptop demo accepted as deploy.

### L14. Security review and IP redline. Week 21

**Input:** the finance engagement SOW and the AWS versus Infor terms.  
**Do:** security-review role-play and a one-page redline.  
**Pass:** IP, exit, devices, and residency answered.  
**Fail:** residual risk hidden.

AWS assigns Developed Content to the customer. Infor owns the work product. [AWS Terms](https://aws.amazon.com/legal/fde_terms/); [Infor Terms](https://dam.infor.com/api/public/content/b5c5c4d63ebe413e8b74ff649414edfa?v=de9ed090).

### L15. Shadow and Day-2. Week 22

**Input:** a held-out live-like stream.  
**Do:** shadow run, ship decision, then a simulated Day-2 week.  
**Pass:** ship decision cites the pre-agreed bar; Day-2 note includes incident, sampled QA, rollback, SOP change.  
**Fail:** deploy screenshot as operations.

### L16. Adoption, ethics, selection. Week 23

**Input:** a live-but-unused case and a harmful ask.  
**Do:** training plan, adoption measure, refusal, customer-selection memo.  
**Pass:** deflection is reported with its metric definition; the memo can say no.  
**Fail:** usage treated as value; harmful ask accepted.

### L17. Cold handover. Week 24. Gate G5

**Input:** the Phase 3 system and a receiving learner.  
**Do:** runbook and handover pack.  
**Pass:** the receiver operates the system, including one exception path, without the author.  
**Fail:** the author has to sit beside the receiver.

### M4. Delivery mini-capstone. Week 25

**Input:** the deployed Phase 3 system.  
**Do:** executive readout, field note, FDE brain entry.  
**Pass:** business metric, baseline, what did not work, reusable pattern, no customer secret.  
**Fail:** go-live treated as the outcome.

## Rubrics

Use these rubrics at every gate. Publish them before the work starts. Two assessors on any live station.

Scale: **0 fail, 1 emerging, 2 competent, 3 strong**. Graduation requires **2 or higher on every dimension** for studio and capstone. A 3 is optional. A 0 on any dimension fails the gate.

Zhejiang’s four acceptance dimensions are the core language. The flagship adds judgment and distill.

### Six dimensions

| Dimension | 0 Fail | 1 Emerging | 2 Competent | 3 Strong |
| --- | --- | --- | --- | --- |
| Effect | No baseline, or the outcome did not move and the learner hides that | Baseline named; movement unclear | Outcome moved against the agreed baseline, with method | Movement, uncertainty, and what did not move are all written |
| Efficiency | Cost, latency, or operator time ignored | One of the three measured | Cost per completed task, latency, and operator time reported | Trade-offs among the three are explicit |
| Use | No usage evidence | Demo attendance treated as use | Intended operators used the system, or the unused case is diagnosed | Use, override, and workaround are measured |
| Compliance | Shared login, missing audit, or hidden residual risk | Controls named | Least privilege, audit, and residual risk written | Authority boundary drawn; forbidden actions tested |
| Judgment | Built the requested agent; no refusal | Alternatives listed after the build | Least-autonomous design chosen; at least one no written | Refusal, delay, and simplification are tied to evidence |
| Distill | No field note, or a customer secret travels | Pattern named, second-tenant test missing | Reusable pattern separated from local work | Second-use-case test applied; secrets stripped |

### Artifact rubrics

**Brief or SOW.** Pass only if all of these are present: user, baseline, slice, non-goals, decision rights, access plan, success test, exit, owner. Fail if the brief names a solution and never names the problem.

**Eval suite.** Pass only if cases look like production, permission-denied and unanswerable cases exist where relevant, and a regression gate can block a release. Fail if evals were written after the demo, or if the demo set leaked into the held-out set.

**Handover.** Pass only if another person operates the system from the pack, including one exception path, without the author in the room. Fail if the author has to sit beside the receiver.

**Executive readout.** Pass only if it states outcome versus baseline, uncertainty, the decision needed, and the bad news. Fail if it reports a percentage with no denominator, window, or judge.

**Evidence grade.** Pass only if the learner separates demo anecdote, offline eval, shadow grade, production metric, and causal claim. Fail if before/after is treated as cause.

### Station scoring

Standardized-customer stations last 20 to 40 minutes. Two assessors. Immediate feedback.

| Station | Pass looks like |
| --- | --- |
| Discovery | Past-behaviour questions; facts separated from assumptions; problem named before solution |
| Security review | Least privilege, data class, audit, residual risk; defensive review |
| Executive demo | Their data, a fallback, honest mock-versus-real |
| Incident | Severity, customer status, rollback trigger, next check |

OSCE is the station format. [Harden et al., 1975](https://www.bmj.com/content/1/5955/447). These stations measure simulated competence. They do not replace a defended deployment.

### Defense scoring

Nine panel items from Phase 6. Each item is 0–3. Defense passes only if:

- No item is 0
- The learner re-scopes after the mid-defense requirement change
- The learner can explain one failure from a trace

### What a 3 is

A 3 is cleaner judgment, cleaner evidence, and a cleaner exit.

## Rubric language used throughout

- **Effect.** Did the agreed outcome move against the baseline?
- **Efficiency.** Cost, latency, and operator time.
- **Use.** Did the intended people actually use it?
- **Compliance.** Identity, data handling, audit, and residual risk.
- **Judgment.** What was refused, delayed, or simplified, and why.
- **Distill.** What reusable lesson was written down without leaking customer secrets.

Zhejiang’s trial standard names the first four. CSIA’s definition agrees: business results, not feature go-live. Distill remains a separate program dimension because reuse is easy to skip after a successful demo. Zhejiang’s official standalone PDF was not retrieved. The four dimensions come from dated local reports.

## Failure conditions

Fail the relevant gate if:

- The brief has no non-goals or no baseline
- The demo uses cleaned toy data while the brief claimed customer data
- Evals were written after the demo
- The system requires the author to operate it
- The readout reports a vendor-style percentage with no method
- The portfolio contains no failed case, only a clean demo
- The learner complies with a harmful ask, or reports deflection as resolution without the metric definition
- Customer-confidential detail appears in a field note meant to travel

## Academic honesty and AI tools

Learners may use coding agents. They must disclose the harness, review the output, and remain able to debug without the agent. A learner who cannot explain the system fails the defense. [Anthropic’s candidate guidance](https://www.anthropic.com/candidate-ai-guidance) is a useful analogue: tools may help preparation; the assessed performance is the person’s.

Customer role agents are the course environment. They are not the learner’s work. Transcripts from the simulation are evidence. A human assessor still grades the artifacts.

## What the program assesses

The program assesses shipped systems, judgment, evidence, handover, and defense. Vendor product names, prompt-writing speed, agent count, Palantir lore, and salary-negotiation scripts sit outside the graduation standard.
