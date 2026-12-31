# What the course must produce

## The graduate

A graduate of the flagship can enter an unfamiliar organization, find the real workflow, ship a production system against the customer’s data and constraints, prove that the system works, leave the customer able to run and change it, and write down the reusable lesson.

That is the job. The title is unstable. Wikipedia, IDC, Gartner, OpenAI, Salesforce, and the 2026 preprints do not share one definition. Sources: [`18-references.md`](18-references.md) D1, D6, D8, R5, R6. The course therefore teaches a four-part functional test, drawn from Palantir, OpenAI, Ramp, and practitioner writing ([`18-references.md`](18-references.md) D3, R4, R5):

1. The engineer writes or substantially owns production code.
2. The work happens against the customer’s real systems and data.
3. Success is a customer outcome and adoption.
4. Repeated field patterns are supposed to become product, platform, or playbook.

If the fourth condition is missing, the work is consulting or sales engineering under a newer name. The course still teaches that weaker form, because much of the 2026 market is that form. It does not pretend the weaker form is the full craft.

OpenAI adds a lab-specific fifth condition: if existing capabilities already solve the problem, an FDE is typically not needed ([`18-references.md`](18-references.md) R6). AWS adds a buyer-facing exit: the customer should move from observer to co-builder to autonomous operator ([`18-references.md`](18-references.md) R8). Both belong in the course.

## Who the flagship is for

The flagship is for people who can already write and debug production software, or who can reach that bar during Phase 1.

Typical entrants:

- Software engineers with two or more years of production work
- Solutions engineers or consultants who already ship code and want post-sale ownership
- Founders and early-career engineers who have built systems other people used
- Internal enterprise engineers who will become buyer-side FDEs

The flagship is not a first programming course. Labs still ask for four to five years. Palantir and C3.ai still hire new graduates. OpenAI, Anthropic, Google Cloud FDE III, and SpaceXSI typically ask for four to five or more years plus customer-facing production work. SpaceXSI FDE posts are snapshots on the SpaceX Greenhouse board ([`18-references.md`](18-references.md) L11). The program therefore has a bridge, not an open door for people who cannot yet ship. It does not promise new-grad placement at those lab or hyperscaler seats.

## What “best in the market” has to mean

A premium FDE course cannot win by listing more tools than IIT Delhi, or by running a shorter agent bootcamp than Maven. Those programs already exist. The gap is elsewhere.

The flagship has to produce six things current 2026 offerings rarely produce together:

1. **A defended deployment.** Not a notebook, not a chatbot demo, not a multiple-choice certificate. A system that ran against messy data, with evals, identity, a runbook, and a live defense.
2. **Judgment under incomplete information.** Discovery, scoping, saying no, choosing not to use an agent, and walking away from a bad engagement.
3. **Evidence literacy.** The ability to grade a vendor case study, a job post, a salary figure, and a circulating statistic such as the MIT NANDA 95% claim.
4. **An exit.** The customer, or the simulated customer, can operate the system after the learner steps back. Success is buyer independence. Implementation completion is an earlier milestone.
5. **Day-2 ownership.** The learner can run the system after go-live: owner, rollback, sampled QA, and a week of operations, not a deploy screenshot.
6. **Occupational ethics and honest evidence.** The learner can refuse a harmful ask, report a failed pilot, and grade a claim by its denominator, window, and judge.

Employers still screen for shipped systems and judgment. No national occupational qualification exists. A course that sells a certificate without a defended deployment is selling the wrong object.

## What the course refuses to promise

- A job, a salary band, or a placement rate
- That every employer titled FDE is doing the same work
- That Palantir’s model is the only legitimate form
- That a 2026 tool list will still be the stack in 2028
- That a simulated customer is the same as a live customer
- A vendor FDE certificate as a hiring requirement. Live builder posts almost never ask for one
- Travel-free FDE careers. Most builder posts require 20 to 50 percent travel
- New-grad placement at OpenAI, Anthropic, Google Cloud FDE III, or SpaceXSI

Live customer work is the gold standard. High-fidelity simulation is the scalable substitute. The course should say which one a given cohort actually received.

## The engagement arc the whole program follows

Every phase maps onto one engagement, taught in this order:

1. Qualify the work. Is this FDE work, and is the organization ready?
2. Discover the real problem, the real workflow, and the real data owners.
3. Negotiate access. Synthetic or de-identified data can start the build. Production access is a political and security event.
4. Agree the outcome, the baseline, the acceptance bar, and the non-goals.
5. Choose the least-autonomous design that can hit the bar. Manual work, deterministic code, retrieval, a workflow, or an agent.
6. Ship the smallest production slice that creates evidence.
7. Evaluate, shadow, harden, and pass security review.
8. Drive adoption. Train operators. Change the workflow.
9. Hand over. Name the owner. Leave the runbook, the eval suite, and the rollback.
10. Distill. Separate customer-specific work from a reusable pattern, and send that pattern home.

China’s December 2026 CSIA draft organizes a similar sequence as 5D: Discover, Design, Deliver, Distill, Drive. That draft is a group-standard consultation text, not a licence. Comments are due 22 January 2027. Sources: [`18-references.md`](18-references.md) C1, C2. It is still a useful competency map, and the flagship uses it as a cross-check rather than as a syllabus.

## Evidence versus design choice

Some lines in this curriculum are sourced claims. Some are design choices.

| Kind | Examples |
| --- | --- |
| Sourced claim | Four-part test; Gartner forecasts; CSIA 5D; Paluch certification scan; IIT Delhi pass bar |
| Design choice | 36-week length; 20/40/40 grade weights; cohort size; three instructor types; tangent catalogue |

A design choice can be changed. A sourced claim has to be re-checked against the live page. The investor brief is [`19-investor-brief.md`](19-investor-brief.md).

## Success test for the program itself

The program is working if a graduate can sit in a hiring loop and survive four exercises employers actually use or approximate:

1. Decompose a messy operational problem into a v0.
2. Debug a foreign repository or an unfamiliar API.
3. Run a discovery role-play with a customer who cannot write a spec.
4. Design an eval and an acceptance bar a customer would sign.

A fifth exercise belongs in a premium program: defend a handover. If only the learner can run the system, the deployment failed.

## Sources

[`18-references.md`](18-references.md) D1, D3, D6, D8, R4–R6, R8, C1, C2, L2. Hiring exercises: R39, R40.
