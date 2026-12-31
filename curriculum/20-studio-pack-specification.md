# Studio pack specification

This file is the pack spec. Three original fictional packs now exist in [`studio-packs/`](studio-packs/), including one failed-engagement pack. Cohort 1 still needs printed packs, separated instructor keys, and receiving-team scripts rehearsed.

Design date: **31 December 2026**.

The studio design is in [`08-phase-5-studio.md`](08-phase-5-studio.md). This spec says what a pack must contain so instructors can write original cases. Do not copy a third-party course’s fictional customer into a paid pack.

## Purpose of a pack

A pack is a simulated customer. It must be solvable only by discovery, access negotiation, scoping, evals, and handover. A brief that can be solved by reading the first paragraph is not FDE training.

LearnFDE’s published outline hides requirements in stakeholder quotes and plants a conflict. That is the public specimen of contradiction design. Source: [`18-references.md`](18-references.md) U12. The flagship writes its own packs.

## Required contents

Every pack contains:

1. **Sponsor brief.** Names a solution, usually “an agent.” States a business hope. Does not contain the real workflow.
2. **Operator quotes.** At least three operators. At least one quote contradicts the sponsor. At least one quote names a workaround the sponsor does not know.
3. **Messy extract.** Disagreeing exports, missing keys, a scanned document or PDF, and at least one row that must be skipped and reported.
4. **Partial system inventory.** One system with no API. One identity constraint. One undocumented table or file drop.
5. **Security and compliance constraint.** Named: residency, PHI/PCI, jump host, or no production write.
6. **Incomplete baseline.** The number the sponsor quotes is not the number discovery will find.
7. **Planted readiness failure.** Missing owner, missing access, or a use case that should not be an agent.
8. **Missing working team.** Learners must name the customer counterpart who will operate the system. Cursor’s public screening question is the specimen: who will be the working team? Source: [`18-references.md`](18-references.md) R34.
9. **Access politics.** A data owner who can say no. A legal hold, snapshot-versus-live choice, or DBA refusal.
10. **Mid-studio shock card.** Access delayed, metric changed, security rejects a tool, or operators refuse the new workflow.
11. **Handover receiver.** A second team, or a faculty operator, who must run the system from the pack without the authors in the room.
12. **Label.** Fictional, simulated with actors, internal customer, or external customer. Never “live” unless it is live.

## Pack families

These are teaching cases, not claims about real customers.

| Family | Contradiction | Constraint |
| --- | --- | --- |
| Regulated operations | Auto-close versus four-eyes | Audit and maker-checker |
| Healthcare intake | Straight-through processing versus human verification | PHI; scans and faxes |
| Support deflection | Deflection target versus resolution quality | Help centre that changes weekly |
| Industrial or field operations | Dashboard request versus scheduling failure | Missing parts; no admin rights |
| Internal enterprise | Speed versus buyer independence | Vendor pilot the internal team cannot run |

At least one pack in each cohort is a **failed-engagement pack**. The honest outcome is a postmortem, a refused build, or a live-but-unused adoption incident. A team that forces a demo fails.

## What a pack must not contain

- A cleaned toy dataset labeled as customer data
- A single stakeholder
- A use case that is obviously an agent
- A real customer’s confidential data
- A vendor case-study percentage presented as the baseline
- Palantir, OpenAI, or any live customer as the fictional company

## Grading hooks

The pack must make these failure conditions observable:

- Build started before the brief named user, baseline, non-goals, and access plan
- Evals written after the demo
- Demo on cleaned data
- System only the author can run
- Field note that leaks customer-confidential detail
- Readout that reports a percentage with no method

Rubric language: effect, efficiency, use, compliance, plus judgment and distill. See [`10-assessment-and-artifacts.md`](10-assessment-and-artifacts.md).

## Live-customer substitution

A live customer may replace a pack only when all of these exist:

- Named sponsor and named internal owner
- Data rules and a scoped outcome
- Not a bet-the-business system
- No SLA the school cannot keep
- Senior reviewer before anything reaches the customer

Taylor Software Studio is the published analogue for real external customers. The paper itself says the projects are not “bet the business” work. The named-owner, SLA, and senior-reviewer rules are a design choice. Source: [`18-references.md`](18-references.md) P12.

The certificate must say whether the cohort used a pack or a live customer.

## Minimum set before cohort 1

1. One regulated-operations pack. Written: [`studio-packs/01-northline-mutual.md`](studio-packs/01-northline-mutual.md)
2. One support pack. Written: [`studio-packs/02-harbor-and-pine.md`](studio-packs/02-harbor-and-pine.md)
3. One failed-engagement pack. Written: [`studio-packs/03-ashford-components.md`](studio-packs/03-ashford-components.md)
4. Instructor keys: true workflow, true baseline, planted failure, expected refusal. Written beside each pack.
5. A receiving-team script for the cold handover. Written in each instructor key.

The packs are teaching cases. The studio is still untaught until a cohort runs them.

## Sources

[`18-references.md`](18-references.md) U12, R12, R34, P12. Pack families and safety rules are design choices.
