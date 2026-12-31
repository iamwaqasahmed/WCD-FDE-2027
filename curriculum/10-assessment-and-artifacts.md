# Assessment and artifacts

## What assessment is for

Employers do not hire FDEs because a learner passed a 40-question multiple-choice exam. They hire people who can decompose a mess, work in a foreign system, talk to a customer, and prove a system works. The assessment battery copies that.

Vendor certificates and council exams can sit beside the program as optional literacy. They are not the graduation standard.

## Grade weights

| Component | Weight |
| --- | --- |
| Phase labs and mini-capstones | 20% |
| Studio engagement | 40% |
| Capstone and live defense | 40% |

Phase 0 is routing, not a grade.

Formative practicals run every two or three weeks: 20 to 40 minute stations for discovery, security review, executive demo, and incident. Two assessors. Rubric published in advance. This is deliberate practice, not a webinar on customer EQ.

Work-sample assessment belongs at exit. Schmidt and Hunter’s 1998 meta-analysis found work-sample tests among the stronger predictors of job performance ([`18-references.md`](18-references.md) P8). That paper is not an FDE study. The flagship uses it as assessment design, not as proof that this course predicts hiring. Situational-judgment items can help the diagnostic. They are not the diploma.

## The four hiring exercises

These run as drills in Phases 1, 2, and 6, and again in the hiring pack.

1. **Decomposition.** A vague operational problem. Produce a v0, alternatives, and a first slice. Palantir’s public advice: deliver a functioning idea first, then expand.
2. **Foreign system.** An unfamiliar repo or API. Make it work. Explain what you learned.
3. **Customer role-play.** A sponsor with a solution, an operator with the real workflow, and a blocker. Write the recap.
4. **Eval design.** Given a proposed AI feature, write the acceptance bar, the golden-set plan, and the critical errors.

A fifth drill is required for graduation:

5. **Handover.** Another person operates the system from the pack, including one exception path.

Judgment drills, run in Phases 2, 4, and 6:

6. **Scoping oral.** A Friday-night urgent request or a staff-augmentation ask. Grade the questions, the workaround, and the refusal.
7. **Problem SOW.** Define the problem, metrics, non-goals, decision rights, and exit. Mid-engagement, inject a better solution path. Grade whether the learner can change the build without losing the problem.
8. **Adoption incident.** The system is live and unused. Grade the diagnosis and the next two weeks of action.
9. **Executive readout.** Ten minutes. Outcome versus baseline, uncertainty, decision needed, no hidden bad news.
10. **Productization review.** After two engagements, say what should become product and what should stay local.
11. **Day-2 operations.** After go-live, run a simulated week: incident, sampled QA, rollback trigger, SOP change.
12. **Ethics refusal.** A harmful customer ask, or pressure to report a flattering metric. Grade the refusal and the honest alternative.
13. **Evidence grade.** Given a claimed outcome, write the denominator, window, judge, and what the claim does not prove.
14. **NHS FDP pack.** Grade five public claims. Do not treat before/after as cause.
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
| Acceptance case | The learner can sign off on operational evidence, not a demo |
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
| NHS FDP claim grade | The learner can grade a public procurement without treating before/after as cause |
| Contract redline | The learner can read IP, exit, devices, and residency |
| Customer-selection memo | The learner can refuse a customer, a data use, or a workflow |
| Failed-engagement postmortem | The learner can report a deployment that did not work |
| Day-2 operations note | The learner can own the system after go-live |
| Defense recording or panel score | The learner can stand behind the work |

Scored rubrics are in [`24-rubrics.md`](24-rubrics.md). Gates are in [`21-competency-and-gates.md`](21-competency-and-gates.md).

## Rubric language

Use the same four dimensions throughout:

- **Effect.** Did the agreed outcome move against the baseline?
- **Efficiency.** Cost, latency, and operator time.
- **Use.** Did the intended people actually use it?
- **Compliance.** Identity, data handling, audit, and residual risk.

Zhejiang’s trial standard names those four acceptance dimensions. They are a clean grading language even though the standard is provincial and not a licence. CSIA’s definition agrees: business results, not feature go-live. Distill remains a separate program dimension because reuse is easy to skip after a successful demo.

Add two program-specific dimensions:

- **Judgment.** What was refused, delayed, or simplified, and why.
- **Distill.** What reusable lesson was written down without leaking customer secrets.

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

Learners may use coding agents. They must disclose the harness, review the output, and remain able to debug without the agent. A learner who cannot explain the system fails the defense. Anthropic’s candidate guidance for its own interviews is a useful analogue: tools may help preparation; the assessed performance is the person’s ([`18-references.md`](18-references.md) R41).

## What not to assess

- Memorised vendor product names
- Speed of prompt writing
- Number of agents in the architecture
- Recitation of Palantir lore
- A salary negotiation script as a substitute for a deployment

## Sources

[`18-references.md`](18-references.md) P7, P8, P13, R39, R41, C2, C3, U4. Zhejiang’s four acceptance dimensions come from dated local reports. The official standalone PDF was not retrieved.
