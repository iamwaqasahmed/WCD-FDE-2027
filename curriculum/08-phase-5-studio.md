# Phase 5. Studio

**Weeks 26–32. About 90 to 105 hours.**

## Purpose

Run one engagement end to end. The earlier phases taught the parts. The studio forces the parts to collide: a contradictory brief, delayed access, a security objection, a moving stakeholder, and a handover to someone else.

## Engagement design

Each studio team of three or four learners receives a customer pack. Packs rotate across cohorts. The first three packs are in [`studio-packs/`](studio-packs/). Learners do not receive the instructor keys. Each pack contains:

- A sponsor brief that names a solution, usually “an agent”
- Operator quotes that contradict the sponsor
- A messy data extract and a partial system inventory
- A security and compliance constraint
- A baseline that is incomplete until discovery
- A planted readiness failure: missing owner, missing access, or a use case that should not be an agent
- A missing working team. The learners must name the customer counterpart who will operate the system.
- At least one pack family is taught as a failed engagement: the team must write the postmortem, not force a demo.

Live customer studios may replace the pack when a sponsor, data rules, and a scoped outcome exist. The certificate must say which mode the cohort used.

## Suggested pack families

These are teaching cases, not claims about real customers.

1. **Regulated operations.** A review workflow with maker-checker and audit. The contradiction: auto-close requests versus a hard four-eyes rule.
2. **Healthcare intake.** Referrals arriving as scans and faxes. The contradiction: straight-through processing versus mandatory human verification.
3. **Support deflection.** A help centre that changes weekly, plus an order-status tool. The contradiction: deflection target versus resolution quality.
4. **Industrial or field operations.** Work orders, missing parts, quality issues. The contradiction: a dashboard request versus a scheduling failure.
5. **Internal enterprise.** A buyer-side team trying to absorb a vendor pilot. The contradiction: speed versus the ability to run the system after the vendor leaves.

LearnFDE’s named industry briefs are a useful public specimen of contradiction design. The flagship writes its own packs and keeps them current.

## Week-by-week studio

### Week 26. Qualify and discover

- Kickoff with sponsor and operators
- Qualification memo: outcome, sponsor, experts, access, measurement
- Week-one infrastructure request list
- Workflow map, stakeholder map, baseline attempt
- Readiness checkpoint
- Draft brief

Gate: no build starts until the brief names the user, the baseline, the non-goals, and the access plan.

### Week 27. Access and data

- Data-owner negotiation
- Extract, clean, reconcile
- Identity and permission design
- Updated feasibility note

Gate: the team can show what data it has, what it does not have, and what it will do meanwhile.

### Week 28. Slice and eval

- Smallest production slice
- Golden set v1
- First eval run
- Demo to operators on their data

Gate: eval cases exist before the demo is treated as progress.

### Week 29. Integrate and harden

- Customer-system integration
- Permission filtering
- Guardrails and traces
- Security pre-review

### Week 30. Shadow and revise

- Shadow mode
- Failure clustering
- Scope change handled in writing
- Acceptance bar locked

### Week 31. Adopt, hand over, and run Day-2

- Operator training
- Runbook
- Another team operates the system from the pack
- Adoption metrics
- Simulated Day-2: sampled QA, one incident, rollback trigger, SOP change
- Cold handover: the receiving team follows the pack without the authors in the room

### Week 32. Distill and studio review

- Field note
- Executive readout
- Studio review with instructors
- Individual contribution defense. Team success does not hide a passenger

## Roles inside the team

Rotate roles so every learner practises more than coding:

- Engagement lead: scope, stakeholders, readout
- Integration lead: data, identity, systems
- Evaluation lead: golden set, traces, ship decision
- Delivery lead: deploy, runbook, handover

On a three-person team, evaluation and delivery can combine. On a live customer studio, a faculty Echo plays sponsor and blocker.

## Artifacts

The full artifact pack from [`01-must-include-map.md`](01-must-include-map.md), produced under studio conditions.

## Assessment

Studio is 40% of the program grade. Weights:

- Outcome and eval evidence: 30%
- Field craft and scope: 25%
- Production quality and security: 25%
- Handover and distill: 20%

A beautiful demo with no evals fails. A strong model with no handover fails. A successful handover of the wrong problem fails.

## Instructor notes

Inject one mid-studio shock: access delayed, sponsor changes the metric, security rejects a tool, or operators refuse the new workflow. The grade includes how the team re-scopes, not whether they predicted the shock.

## Sources

Pack design: [`20-studio-pack-specification.md`](20-studio-pack-specification.md). LearnFDE contradiction briefs: [`18-references.md`](18-references.md) U12. Anthropic playbook: R12.
