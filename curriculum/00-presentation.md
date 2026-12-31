# Presentation

Curriculum design date: **31 December 2026**.

This plan is a design. It has not been taught. The book, the video course, the simulation, the finance problem, and the lab repositories are specified. They are not yet built.

## Opening

We are building a Forward Deployed Engineering course in three parts: a book, a video course, and an interactive simulation.

Learners read the curriculum, watch it being taught, and do it themselves. The simulation is the key idea.

The whole course surrounds one company and one problem. We start with finance. Healthcare comes next. The finance problem will be written later, and it must be large enough to carry every FDE step. Book, video, and simulation all go through that same problem.

A graduate can enter an unfamiliar organization, find the real workflow, ship a production system against the customer’s data and constraints, prove that the system works, leave the customer able to run and change it, and write down the reusable lesson.

## The job

The course teaches a four-part functional test:

1. The engineer writes or substantially owns production code.
2. The work happens against the customer’s real systems and data.
3. Success is a customer outcome and adoption.
4. Repeated field patterns become product, platform, or playbook.

If the fourth condition is missing, the work is consulting or sales engineering under a newer name.

Sources: [Palantir, Dev versus Delta](https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87); [OpenAI, What FDE means](https://openai.com/index/forward-deployed-engineering-means/); [Ramp](https://engineering.ramp.com/post/forward-deployed-engineering).

## The gap

2026 produced certificates, bootcamps, institute programs, vendor academies, and books. Employers still screen for shipped systems and judgment. [Paluch’s scan](https://szymonpaluch.com/blog/posts/forward-deployed-engineer-certification) of 220 FDE-family posts found zero Claude, Anthropic, or OpenAI certifications named.

The scarce crafts are production ownership after go-live, data-access politics, cold handover, productization, occupational ethics, and evidence grading of claims.

## The product

| Product | Length | Claim |
| --- | --- | --- |
| Intensive | 6 weeks | Book, video, and the finance problem through scoping and an eval plan. Not job-ready FDE. |
| Flagship | 36 weeks part-time, or 24 weeks full-time. About 450 to 540 hours. | Full book, full video course, one finance engagement from beginning to end, external defense. |
| Residency | 12 months after the flagship | Second live cycle, maintenance, handover, workplace assessment. |

The flagship is for people who can already write and debug production software, or who can reach that bar in Phase 1.

## The three parts

| Part | Learner | What it is |
| --- | --- | --- |
| Book | Logs in and reads | The whole curriculum as written text, as on O’Reilly |
| Video course | Watches | The whole process taught on video, as on Udemy or Coursera. The instructor role-plays the FDE and the finance company’s people. |
| Interactive simulation | Does | The learner enters the finance company as the FDE. Agents wear different hats: CEO, HR, technology chief, operators, and others. A harness gives them the company context and the restrictions. The learner asks the questions. The agents answer from their roles. |

Together, the agents and the harness behave like a real company. Chat alone does not finish a stage.

Detail: [`02-delivery.md`](02-delivery.md).

## The finance problem

The flagship stays inside one finance company and one finance problem, from the opening request to handover and defense.

We are not presenting that problem today. Problem creation is a separate task. The problem must be complicated enough that the learner has to qualify the work, discover the real workflow, negotiate access, handle hostile data, scope, choose the least-autonomous design, ship, evaluate, pass security review, operate after go-live, drive adoption, face an honest-metric or ethics pressure, hand over, distill, and defend.

A partner company may later supply a real finance engagement. Healthcare will reuse the same steps on a new company and a new problem.

Detail: [`06-company-problem.md`](06-company-problem.md).

## How a week works

1. Read the book chapter.
2. Watch the video unit.
3. Do the lab, and enter the simulation when the week has customer work.
4. Submit the artifact.

A live studio hour still exists for coaching.

Week map: [`01-program.md`](01-program.md). Syllabus: [`03-syllabus.md`](03-syllabus.md).

## How graduation works

**Defended** means the learner passed the gates, the studio, the capstone, the handover test, and the live defense. **Participated** means attendance without that standard.

Grade weights: labs and mini-capstones 20 percent. Studio 40 percent. Capstone and live defense 40 percent.

Graduation requires 2 or higher on every dimension for studio and capstone: effect, efficiency, use, compliance, judgment, distill.

The live defense is 45 to 60 minutes. The panel changes one requirement mid-defense. A learner who cannot explain a failure from a trace fails.

Detail: [`04-assessment.md`](04-assessment.md).

## What we refuse to promise

- A job, a salary band, or a placement rate
- That every employer titled FDE is doing the same work
- That a simulated company is a live customer
- That finishing the book or the videos is graduation
- That this curriculum has already been taught
- That the certificate is a government licence

## What exists today, and what still has to be built

Exists today: the curriculum, syllabus, assessment, rubrics, gates, and the design of the book, the video course, and the simulation.

Still to build before cohort 1:

1. The finance company and the finance problem
2. The book, published behind login
3. The video course, including the role-played finance engagement
4. The simulation harness and the finance-company agents
5. The lab repositories
6. Assessor training and the three instructor types

## Risks

- The certificate must say the work was simulated with agents.
- Cohort size is a quality constraint. Design choice: 16 to 24 learners.
- Unpaid learner labor on production systems is refused.
- The course grades public outcome claims. It does not sell vendor percentages as proof.
- Faculty must be able to freeze a story, replay a transcript, and override an agent that broke role.

## Close

The course is a book, a video course, and a simulation, all on one finance problem. The learner reads the work, watches it taught, and does it as the FDE inside that company.

Graduation is a defended deployment, a cold handover, and a live defense.

The full plan starts at [`README.md`](README.md).
