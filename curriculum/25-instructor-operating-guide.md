# Instructor operating guide

This file is how the flagship is run. It is a design, not a record of a taught cohort.

Design date: **31 December 2026**.

## Cohort size

Design choice: **16 to 24 learners**. Teams of three or four. Two assessors on every live station.

Reason: standardized-customer stations and cold handover need instructor time. A 200-person batch cannot run them. IIT Kharagpur’s public page printed batch size 200. Source: [`18-references.md`](18-references.md) U4. The flagship does not copy that size.

## Faculty roles

Three instructor types, from [`02-flagship-architecture.md`](02-flagship-architecture.md):

1. Practising or recently practising FDE. Runs the customer studio.
2. Production engineer. Can fail a weak system.
3. Security, evaluation, and evidence reviewer.

On a live customer studio, a faculty Echo plays sponsor and blocker.

## Weekly rhythm

- One live studio or seminar, two to three hours
- One technical lab or field exercise
- Assigned primary reading
- One artifact due

Office hours cover debugging and rehearsal of customer conversations.

## How to run a week

1. Open with the gate or artifact due.
2. Model one conversation or debug. Cognitive apprenticeship. Source: [`18-references.md`](18-references.md) P9.
3. Learners do the next one with coaching.
4. Collect the artifact.
5. Score against [`24-rubrics.md`](24-rubrics.md).
6. Write the fail or pass against [`21-competency-and-gates.md`](21-competency-and-gates.md).

## Studio operations

- Assign a pack from [`studio-packs/`](studio-packs/).
- Do not give learners the instructor key.
- Inject one mid-studio shock from the pack.
- Week 31: a different team receives the handover pack. Authors leave the room.
- Week 32: individual contribution defense. Team success does not hide a passenger.

## Live customer substitution

Use a live customer only when the rules in [`20-studio-pack-specification.md`](20-studio-pack-specification.md) are met. Label the certificate with the mode the cohort actually received.

## AI tools

Learners may use coding agents. They must disclose the harness, review the output, and remain able to debug without the agent. A learner who cannot explain the system fails the defense. Anthropic’s candidate guidance is the analogue. Source: [`18-references.md`](18-references.md) R41.

## What instructors must not do

- Call a fictional client live
- Pass a demo with no evals
- Pass a system only the author can run
- Recite a vendor percentage as a founding fact
- Sell the certificate as a licence

## Before cohort 1

1. Build the lab repositories named in [`23-lab-and-minicapstone-specs.md`](23-lab-and-minicapstone-specs.md)
2. Print the three studio packs and keep the instructor keys separate
3. Train assessors on the rubrics
4. Re-open fees, dates, and syllabi before any public comparison page
5. Hire the three instructor types

## Sources

[`18-references.md`](18-references.md) P9, R41, U4. Cohort size and weekly rhythm are design choices.
