# Delivery

The course is three parts on one logged-in platform. Book, video, and simulation all follow the same finance problem. The problem itself is written later. Step list: [`06-company-problem.md`](06-company-problem.md).

| Part | Learner | Job |
| --- | --- | --- |
| Book | Reads | The curriculum in text |
| Video course | Watches | The curriculum taught, including role-play |
| Simulation | Does | The learner enters the finance company as the FDE |

Reading or watching is required. Graduation requires doing the work and defending it.

## Book

The whole curriculum is written as a book. Learners log in and read it on the program platform, as a subscriber reads a book on [O’Reilly](https://www.oreilly.com/).

The book contains the job test, the engagement arc, week-level teaching, lab and artifact instructions, worked examples, assigned readings with grading notes, and how each week uses video and simulation.

| Book part | Weeks | Chapters |
| --- | --- | --- |
| Front matter | — | Graduate, three parts, finance problem, how to use the course |
| Phase 0 | 1 | The job, posting literacy, diagnostic |
| Phase 1 | 2–6 | Role, production craft, first customer conversation, evidence grading |
| Phase 2 | 7–12 | Discovery, access, hostile data, identity, scoping |
| Phase 3 | 13–19 | Least-autonomous design, retrieval, agents, MCP, evals, cost |
| Phase 4 | 20–25 | Deploy, security, shadow, Day-2, adoption, ethics, handover, distill |
| Phase 5 | 26–32 | The same finance engagement under studio pressure |
| Phase 6 | 33–36 | Finish, hand over, defend, hiring pack |
| Back matter | — | Templates, rubrics, reading list |

Each chapter ends with the video unit, the artifact, and, when the week has customer work, the simulation task.

Login is required. Progress is recorded. Opening a chapter is not completing the week. Assigned third-party books stay assigned readings. Instructor keys stay out of the learner book.

## Video course

A complete video course teaches the whole process, like a course on Udemy or Coursera. It follows the same finance problem.

The instructor role-plays the engagement: the forward deployed engineer, and the people at the finance company, such as the CEO or a product manager. A small faculty cast may share those hats: sponsor, product or operations lead, technology chief, operators, data owner, security, HR or people, finance or quality.

The camera stays on the work: discovery, a data owner saying no, a ship decision, a refused ask, a handover, a failed path.

| Video part | Weeks | What the learner watches |
| --- | --- | --- |
| Orientation | 1 | The job, a washed posting, a diagnostic walkthrough |
| Foundations | 2–6 | An FDE week, inherited-code debug, API failure, first discovery call, evidence grading |
| Field craft | 7–12 | Shadowing, operator interviews, a data-owner no, reconciliation, scoping, a written refuse |
| Production AI | 13–19 | Adaptation, permissioned retrieval, bounded agent, MCP, eval gate, traces |
| Enterprise delivery | 20–25 | Deploy, security review, shadow, Day-2, adoption, ethics refusal, handover, distill |
| Studio | 26–32 | The same engagement under pressure, including a shock and handover |
| Capstone | 33–36 | The same engagement finished, then a defense |

The learner reads the chapter, watches the unit, then does the next one. That is cognitive apprenticeship. [Collins, Brown, and Newman](https://doi.org/10.5840/thinking19888129).

Login is required. Units are sequenced and rewatchable. Captions sit beside the video. The video may show more of the true workflow than the learner book, because it is a worked example. The learner still has to do the work.

## Simulation

The learner logs in and enters the finance company as the FDE. The company is a cast of AI agents. A harness gives those agents the whole context: what the company is, who the CEO is, and what restrictions apply. The learner asks the questions. The agents answer from their roles.

The story runs from beginning to end: qualify, discover, negotiate access, agree outcome and non-goals, choose the least-autonomous design, ship, evaluate, pass security review, drive adoption, hand over, distill.

### Cast

| Agent | Hat | Behaviour |
| --- | --- | --- |
| CEO | Sponsor | Names a solution and a hopeful metric. Does not know the workaround. |
| Product or operations lead | Workflow owner | Knows the SOP. Must be named as the working team. |
| Operators | People who do the work | Contradict the sponsor. Name exceptions. |
| Technology chief | Systems and identity | Will not invent an API that does not exist. |
| Data owner | Access | Can say no. Snapshot or mask only with a named owner. |
| Security or compliance | Review | Identity, residency, audit, residual risk. |
| Finance or quality | Metric | Challenges a flattering number. |
| HR or people | Adoption and harm | Job fear, covert scoring, or a refusal case. |
| Receiving owner | Handover | Must run the system after the FDE steps back. |

A small company may combine seats. It may not collapse every seat into one agreeable assistant. Interviews are led by the learner.

### Harness

The harness holds company identity, role roster, true workflow, true baseline, planted failure, mid-story shock, what each role knows and will not volunteer, access state, data fixtures, restrictions, and the story clock.

Each role receives only the slice of context that role would have. The CEO does not recite the operator workaround. The data owner does not grant standing admin access because the learner asked politely.

The workplace includes a directory, meeting requests, document and data rooms that open only as access is granted, change requests, transcripts, and an artifact desk. Chat alone does not complete a stage.

### Rules

- Label the story simulated with agents.
- Keep instructor keys inside the harness.
- Do not open a stage because the learner asked the CEO to start building. Gates: [`04-assessment.md`](04-assessment.md).
- Fire a mid-story shock: access delayed, metric changed, security rejects a tool, or operators refuse the new workflow.
- Require a receiving owner, or a human receiver, to run the handed-over system.
- Keep transcripts. A human assessor grades the artifacts.
- Fail a learner who cannot explain a decision made in the simulation.

| Weeks | Simulation work |
| --- | --- |
| 1 | Enter the finance company. Interview the CEO. Write what was claimed and what was not asked. |
| 5 | First discovery conversation with sponsor and operator agents. |
| 7–8 | Shadow the workflow. Interview operators. Hear a data-owner no. |
| 11–12 | Scope the brief. Write proceed, delay, or refuse. |
| 21 | Security-review interview. |
| 23 | Adoption, ethics refusal, customer selection. |
| 24 | Handover to the receiving owner. |
| 26–32 | Continue the same engagement under studio pressure. |
| 33–36 | Finish, hand over, and defend that same engagement. |

Engineering labs still run as labs. The simulation is the customer.

## Platform

- Login is required for book, video, simulation, labs, and submissions.
- Progress is recorded per part.
- Each learner or studio team has a company instance.
- Faculty can freeze a story, replay a transcript, and override an agent that broke role.
- Customer agents are the course environment. Coding agents on labs follow the honesty rule in [`04-assessment.md`](04-assessment.md).

## Build

Before cohort 1: write the finance problem, write the book, record the video course, build the harness and the finance-company agents, and rehearse the engagement from beginning to end.
