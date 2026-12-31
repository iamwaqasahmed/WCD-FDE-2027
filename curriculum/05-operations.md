# Operations and readings

This file is how the flagship is run, how the finance problem is prepared, and which texts are assigned. Delivery: [`02-delivery.md`](02-delivery.md). Required FDE steps: [`06-company-problem.md`](06-company-problem.md).

## Cohort size

Design choice: **16 to 24 learners**. Teams of three or four. Two assessors on every live station.

Standardized-customer stations and cold handover need instructor time. [IIT Kharagpur’s public page](https://www.futurense.com/iit-kharagpur/executive-pg-certification-in-forward-deployed-ai) printed batch size 200. The flagship uses a coachable size.

## Faculty roles

1. Practising or recently practising FDE. Runs the customer studio.
2. Production engineer. Can fail a weak system.
3. Security, evaluation, and evidence reviewer.

On a live customer studio, a faculty Echo plays sponsor and blocker.

## Weekly rhythm

- Read the book chapter on the logged-in platform
- Watch the matching video unit
- Do the lab, and enter the simulation when the week has customer work
- One live studio or seminar, two to three hours, for coaching
- Assigned primary reading
- One artifact due

Office hours cover debugging and rehearsal of customer conversations.

## How to run a week

1. Open with the gate or artifact due.
2. Model one conversation or debug. Cognitive apprenticeship. [Collins, Brown, and Newman](https://doi.org/10.5840/thinking19888129).
3. Learners do the next one with coaching.
4. Collect the artifact.
5. Score against the rubrics in [`04-assessment.md`](04-assessment.md).
6. Write the fail or pass against the gates in the same file.

## Studio operations

- Assign the finance company. The default form is the interactive simulation.
- Keep instructor keys inside the harness and with faculty.
- Inject one mid-studio shock from the finance problem.
- Week 31: a different team, or the receiving-owner agent, receives the handover pack. Authors leave the room.
- Week 32: individual contribution defense. Team success does not hide a passenger.

## Live customer substitution

Use a live customer only when the substitution rules below are met. Label the certificate with the mode the cohort actually received.

## AI tools

Learners may use coding agents. They must disclose the harness, review the output, and remain able to debug without the agent. A learner who cannot explain the system fails the defense. [Anthropic candidate guidance](https://www.anthropic.com/candidate-ai-guidance).

## Instructor constraints

- Label every client as fictional, simulated with agents, simulated with actors, internal, or live
- Require evals before a demo counts as progress
- Require a cold handover
- Grade vendor percentages as claims
- Describe the certificate as a program credential

## Before cohort 1

1. Write the finance problem so that every step in [`06-company-problem.md`](06-company-problem.md) is required.
2. Write the book and publish it behind login.
3. Record the video course, including the role-played engagement.
4. Build the simulation harness and the finance-company agents.
5. Build the lab repositories named in [`04-assessment.md`](04-assessment.md).
6. Keep the instructor keys separate from the learner materials.
7. Train assessors on the rubrics.
8. Decide live-customer versus simulation policy for cohort 1.
9. Hire the three instructor types.
10. Re-open fees, dates, and syllabi before any public comparison page.
11. Rehearse the finance company: agents keep secrets, refuse when they should, and contradict the sponsor.

## Risks the operators have to manage

- **Simulation risk.** The certificate must say which mode a cohort received: agent company, human actors, internal customer, or live customer.
- **Instructor risk.** Cohort size is a quality constraint.
- **Live-customer risk.** Unpaid learner labor on production systems is refused. A live studio needs a named owner, data rules, and a senior reviewer.
- **Title risk.** The market is washing the title. The course teaches students to reject washed seats.
- **Evidence risk.** Public outcome claims are thin. The course grades claims.
- **Licence risk.** No national FDE licence exists.

## Finance-problem specification

The finance problem is a simulated customer. It must be solvable only by discovery, access negotiation, scoping, evals, and handover. A brief that can be solved by reading the first paragraph is not FDE training.

[LearnFDE](https://learnfde.dev/curriculum.html) hides requirements in stakeholder quotes and plants a conflict. That is the public specimen of contradiction design. Write an original finance problem. Do not copy a third-party course’s fictional customer into a paid pack.

### Required contents

1. **Sponsor brief.** Names a solution, usually “an agent.” States a business hope. The real workflow is discovered.
2. **Operator quotes.** At least three operators. At least one quote contradicts the sponsor. At least one quote names a workaround the sponsor does not know.
3. **Messy extract.** Disagreeing exports, missing keys, a scanned document or PDF, and at least one row that must be skipped and reported.
4. **Partial system inventory.** One system with no API. One identity constraint. One undocumented table or file drop.
5. **Security and compliance constraint.** Named: residency, PHI/PCI, jump host, or no production write.
6. **Incomplete baseline.** The number the sponsor quotes is not the number discovery will find.
7. **Planted readiness failure.** Missing owner, missing access, or a use case that should not be an agent.
8. **Missing working team.** Learners must name the customer counterpart who will operate the system. [Cursor’s public screening question](https://ai.engineer/talks/APqXGyCoGW4-forward-deployed-engineering-at-cursor) is the specimen: who will be the working team?
9. **Access politics.** A data owner who can say no. A legal hold, snapshot-versus-live choice, or DBA refusal.
10. **Mid-studio shock card.** Access delayed, metric changed, security rejects a tool, or operators refuse the new workflow.
11. **Handover receiver.** A second team, or a faculty operator, who must run the system from the pack without the authors in the room.
12. **Label.** Fictional, simulated with agents, simulated with actors, internal customer, or external customer.

The honest outcome of at least one flagship path is a postmortem, a refused build, or a live-but-unused adoption incident. A team that forces a demo fails.

Later verticals can reuse the same contradiction families: regulated operations (auto-close versus four-eyes), healthcare intake (straight-through processing versus human verification), support deflection (deflection target versus resolution quality), industrial operations (dashboard request versus scheduling failure), and internal enterprise (speed versus buyer independence). The first flagship still stays on one finance problem.

### Constraints

- Customer data is messy and labeled as such
- Multiple stakeholders
- The use case may or may not be an agent
- Fictional names stay original
- Baselines come from discovery

### Grading hooks

The problem must make these failure conditions observable:

- Build started before the brief named user, baseline, non-goals, and access plan
- Evals written after the demo
- Demo on cleaned data
- System only the author can run
- Field note that leaks customer-confidential detail
- Readout that reports a percentage with no method

### Live-customer substitution rules

A live customer may replace the finance problem only when all of these exist:

- Named sponsor and named internal owner
- Data rules and a scoped outcome
- Not a bet-the-business system
- No SLA the school cannot keep
- Senior reviewer before anything reaches the customer

[Taylor Software Studio](https://dl.acm.org/doi/10.1145/1953163.1953209) is the published analogue. The paper itself says the projects are not “bet the business” work. The named-owner, SLA, and senior-reviewer rules are a design choice.

### Minimum set before cohort 1

1. Write the finance company and the finance problem so that every step in [`06-company-problem.md`](06-company-problem.md) is required.
2. Write the instructor key: true workflow, true baseline, planted failure, expected refusal.
3. Write the receiving-owner script for the cold handover.
4. Load that problem into the book, the video course, and the simulation.

## Design stance

There is no standard FDE credential. Employers still screen for shipped systems and judgment. [Paluch’s 2 October 2026 scan](https://szymonpaluch.com/blog/posts/forward-deployed-engineer-certification) of 220 FDE-family posts found zero Claude, Anthropic, or OpenAI certifications named.

The scarce hours belong to six crafts: production ownership after go-live; data-access politics, including a simulated no; cold handover; productization and field-to-product write-back; occupational ethics; evidence grading of claims.

License rule for a commercial course: prefer original labs. CC BY and MIT sources such as KleenPulse, Asresh, thepandanlabs, and vrdivi can be cited and adapted with attribution. Fan Bing, Richard Xu, and [goday](https://github.com/goday-org/FDE-Handbook) restrict commercial reuse. Assign them as reading where the licence allows.

Do not spend the flagship reteaching FastAPI, basic RAG, or “what is an FDE.” Those are already free. Use them as prerequisites or bridge work.

Refuse certificate theater, frozen 2026 tool lists, batches too large to coach, unpaid learner labor on production systems, outcome guarantees, and portfolios the learner cannot defend. Do not call a fictional or simulated client “live.” [Scaler](https://www.scaler.com/ai-forward-deployed-engineer-course/) calls Meridian Retail both a live client engagement and a realistic simulated client. Teach that disagreement.

## Assigned readings

Snapshot: **31 December 2026**. Quotes used in class must be checked against the live page.

The through-line: FDE is a product strategy that uses embedded engineering to turn messy customer reality into a production outcome and a reusable capability.

### Reading order

1. Palantir, Dev versus Delta; day in the life of an FDSE; day in the life of a Deployment Strategist.
2. Qureshi, Reflections on Palantir. Constantin, The Great Data Integration Schlep.
3. Mabrey, Sorry, that isn’t an FDE. McGrew, YC FDE playbook transcript. [Sankar, The Primacy of Winning](https://www.piratewires.com/p/primacy-of-winning-shyam-sankar-palantir), plus the FDE section of the [29 October 2026 Stratechery interview](https://stratechery.com/2026/an-interview-with-palantir-cto-shyam-sankar-about-the-ai-religious-war/). Full-length Sankar page: [Pirate Wires](https://go.piratewires.com/ti/winning-full-length).
4. Ganesh, Latent Space FDE best practices. [Substack mirror](https://swyx.substack.com/p/forward-deployed-engineer-best-practices). Som Nath. Ramp essay and Ramp AI Engineer talk.
5. First Round, So You Want to Hire a Forward Deployed Engineer. The [“Do you really need…” page](https://review.firstround.com/do-you-really-need-a-forward-deployed-engineer/) is a teaser. a16z, [Palantirization](https://a16z.com/the-palantirization-of-everything/) and [Trading Margin for Moat](https://a16z.com/services-led-growth/). Orosz as market reality. Also [Orosz, less desirable](https://newsletter.pragmaticengineer.com/p/is-the-fde-role-becoming-less-desirable) and [Pulse](https://newsletter.pragmaticengineer.com/p/the-pulse-forward-deployed-engineering-887).
6. OpenAI, What FDE means at OpenAI, and the OpenAI FDE business page. AWS FDE announcement and product page, labeled as vendor method plus marketing.
7. Anthropic Notes from the Field: [collection](https://claude.com/resources/collections/notes-from-the-field), agent playbook and infrastructure note. Microsoft, Transformation capacity. Databricks, four AI architecture patterns.
8. PostHog. Anjor Kanekar.
9. Gartner, 29 September 2026 press release, labeled as forecast. Full research note not retrieved.
10. AI Engineer talks from Cursor, [Cognition](https://ai.engineer/talks/RVxym6mmIns-forward-deployed-engineering-is-done-at-cognition), Decagon, Factory, and Ramp, as company-specific variants. Vendor metrics stay labeled as claims. Cognition outcome percentages are speaker claims without a published measurement method.

### What each source is for

| Source | Teach | Do not teach |
| --- | --- | --- |
| Palantir Dev versus Delta | One capability, many customers versus one customer, many capabilities. Custom versus platform. Consultant distinction. | Palantir as the only legitimate form |
| FDSE day | Daily rhythm. Compose the platform. Production rigor. Meeting hygiene. | Informal field hacking |
| Deployment Strategist day | Echo and Delta as a two-role system. Build in the morning, show the user in the afternoon. One-page product thesis. | Echo as “the non-technical one” |
| Qureshi | Onsite as tacit-knowledge capture. FDE/PD split. Data-access politics. Security as an enabler of integration. | The travel culture as a default course value |
| Constantin | Data integration before AI. Access as politics. Cleaning as judgment. | Assuming a factory already has the logs |
| Mabrey | Form versus function. Outcome ownership with zero authority. Do not copy the costume. | FDE as a staffing pattern |
| McGrew | When not to use FDE. Echo/Delta. Gravel road to paved road. Outcome pricing. Product leverage as a KPI. | FDE for every customer |
| Sankar | FDE as product strategy. Workflow as the unit of value. Sparkling sales engineering. | Extreme intensity as a course requirement |
| Ramp | Always be scoping versus generalize. Lifecycle ownership. | Saying yes as the job |
| OpenAI Jarvis | Deployment gap. Outcome, then scale. Making the team obsolete for a solved class of problem. | Demo as proof |
| OpenAI business page | Fit criteria. Not professional services. | Sales copy as an audit |
| AWS | 45-day sprints. Observer to co-builder to operator. | Vendor claims as Palantir |
| Anthropic playbook | 13 steps. ARD. Acceptance criteria. Shadow mode. Named owner. | Agent for fully deterministic work |
| Anthropic infrastructure | Week-one request list. Seven-part stack. Expert review of examples. | Discovering missing infra on the first eval run |
| Ganesh | Nouns and verbs. Signal home. Temporary hacks become owned. Report to product. | Last mile without a product loop |
| Som Nath | Monday discovery, Thursday demo, Friday fold-back. Four-way triage. Eval cases as the durable deliverable. | Skipping Friday |
| PostHog | FDE brain. Question, reference, lesson, playbook, skill. | Starting every engagement from scratch |
| First Round | Company-fit diagnostic. Implementation is not FDE. | Hiring for the title |
| a16z pair | Scaffolding versus house. Services can create a moat, or become Accenture for X. | Copying the aesthetic |
| Orosz | Market map. Most FDEs do not seem to contribute back to platforms. | Job-ad language as the job |
| Microsoft | Transformation capacity. Second use case cheaper than the first. Process as performed. | Platform before any use case |
| Databricks | Four authority patterns. Choose the pattern before the agent. | Agent as the control |
| Gartner press release | Buyer phases. Exit as success. 70% and less-than-20% as forecasts. | The full research note. It was not retrieved. |
| Cursor talk | When not to send an FDE. Working team. Staff-aug red flag. | FDE on self-serve customers |
| Cognition talk | Outcome metrics versus token usage. Field as eval set. | Vendor percentages without a measurement method |
| Decagon talk | Written success criteria. Custom to self-serve. Restraint. | Black-box prompts and patches |
| Factory talk | Refuse services migrations. Agent readiness as validation loops. Customer-owned traces. | Theme-park demos |
| Anjor | Grow FDEs in deployment-like conditions. Murder board. | Copying Palantir’s deep end without mentors and a product team |

### Access flags

| Item | Status on 31 December 2026 |
| --- | --- |
| Palantir posts, Qureshi, Constantin, Mabrey, Ramp, OpenAI, AWS, Anthropic, PostHog, Som Nath, Anjor | Public |
| Latent Space Ganesh | Public in this fetch |
| YC McGrew transcript | Public. Also [YouTube](https://www.youtube.com/watch?v=Zyw-YA0k3xo) |
| Sankar Primacy of Winning | Public |
| Stratechery interview | Retrieved in full on this pass. Often paywalled elsewhere. Assign the FDE section. |
| Pragmatic Engineer 2025 deep dive | Free as of November 2026. March and May 2026 Pulse pieces retrieved as free public versions. [Ghost mirror](https://blog.pragmaticengineer.com/the-pulse-forward-deployed-engineering-heats-up-again/) |
| First Round “Do you really need…” | Teaser. Assign “So You Want to Hire…” |
| Gartner | Press release public. Full research note not retrieved. |
| AI Engineer talks | Primary transcripts or official talk pages retrieved. |

### Canonical sequence the readings support

1. Decide whether FDE is the right motion.
2. Pick a consequential outcome with an executive owner and a baseline.
3. Watch the work. Collect nouns, verbs, and exact user phrases.
4. Negotiate access and week-one infrastructure.
5. Scope ruthlessly.
6. Ship a gravel-road solution in production, with evals.
7. Place determinism, human authority, and agent autonomy explicitly.
8. Iterate with users the same day.
9. Fold learning into product, evals, connectors, playbooks, and skills.
10. Leave the customer able to operate, then find the harder problem.

Company talks do not share one definition. Cursor starts with a no-go matrix. Factory refuses services. Decagon equates FDE with product engineering. Cognition maps a coding agent onto the software lifecycle. Ramp automates scoping. Students compare the definitions.

### Method books

- [The Mom Test](https://www.momtestbook.com)
- [Interviewing Users](https://rosenfeldmedia.com/books/interviewing-users-second-edition/), [author page](https://portigal.com/Books/interviewing-users-2/)
- [Teresa Torres, Continuous Discovery Habits](https://www.producttalk.org/continuous-discovery-habits-book/), adapted: weekly operator contact through rollout
- [UK GDS user-research methods](https://www.gov.uk/service-manual/user-research)
- [Marty Cagan, Inspired](https://www.svpg.com/books/inspired-how-to-create-tech-products-customers-love-2nd-edition/), for discovery versus delivery. [SVPG FDE note](https://www.svpg.com/forward-deployed-engineers/)
- [Will Larson, Staff Engineer](https://staffeng.com/book/), for executive writing
- [Maister, The Trusted Advisor](https://davidmaister.com/books.ta/), for trust and self-orientation
- Gulli, Agentic Design Patterns, for T1
- Kleppmann and Riccomini, DDIA second edition. Selected chapters on nonfunctional requirements, encoding, transactions, distributed-systems trouble, and stream processing.
- Bhatnagar, IEEE RE 2026 FDE-RE Layer, as an unvalidated artifact list

### Trade FDE books, assigned with grading notes

Assign as core practitioner texts, TOC retrieved:

- [Vaughan](https://leanpub.com/fde-handbook), fullest lifecycle handbook, still unfinished on 28 December 2026. Leanpub jumped from Appendix A to Appendix C. Do not invent Appendix B.
- [Gayle](https://padengayle.com/book), watch. Only chapters 1–3 were public on this pass. O’Reilly lists December 2027. [O’Reilly listing](https://www.oreilly.com/library/view/the-forward-deployed/0642572416485)
- [Ghanemzadeh](https://ghanemzadeh.com/books/forward-deployed-ai-engineering/), shortest complete arc plus workbook. Amazon listing opened 31 December 2026 and printed a 20-chapter TOC, Packt, 26 November 2026, 218 pages. Author page repeats the MIT 95% claim. The Echo/Delta chapter, as described publicly, redefines those Palantir names. Assign the sequence. Grade the claims. The author says the book is not affiliated with Palantir, OpenAI, or Anthropic.
- [邴越](https://www.tup.com.cn/booksCenter/book_11842501.html), only university-press FDE textbook found. Chapters 4–6 and 11–12 are the FDE core. The author’s 20,000-copy sales claim was not independently verified.
- [Eric W](https://leanpub.com/fde-step-by-step), strongest do-the-engagement lab book found. Write the original finance problem.
- [Bittla](https://bittla.me/ask-the-forward-deployed-engineer.html), practitioner course with locked-down networks and productization of field code. [Companion code](https://github.com/sbittla/forward-deployment-engineer)

Use as cases or context:

- [Gramatikov](https://forwarddeployedbook.com/), Palantir-system reconstruction. Amazon says independent. Marketing repeats the MIT 95% claim. [Chapter list](https://forwarddeployedbook.com/book)
- Fan Bing, commercial delivery cycle and China cases. Open chapter 1 states the NANDA caveats before using the number. Commercial reuse is restricted. [Site](https://fde4.ai/book/)
- Cuofano, Clark, Vijayaragavan, buyer and operating-model decisions. Clark’s 50-chapter TOC was not retrieved.
- Mahapatra, access-as-critical-path and fictional customers. Amazon’s 5,327-page count is suspect. Check the interior before assigning.

Do not assign as FDE textbooks: Farooq, Lakhera, Kodenkiri, Komilov, Khatri as production AI with an FDE label; Trott, Mahesh, Naik, Cook, Niazi, Mann as career and interview; Haouari field guide, researched and drafted with AI tools; [Bommena](https://appliedai360.org/books/fde-forward-deployed-engineer/) until a later-edition TOC is retrieved. The author page on 31 December 2026 still printed Third Edition, 746 pages. Earlier notes recorded a Fourth Edition claim. Teach the edition disagreement.

Do not assign Karp’s *Technological Republic*, Steinberger’s *The Philosopher in the Valley*, or Sankar’s *Mobilize* as operating manuals.

Do not assign a book whose table of contents was not retrieved. No retrieved source showed a Palantir endorsement of any 2026 FDE book.

Suggested pairing, as reading beside the studio: one practitioner manual, one lab book, *The Mom Test* or *Interviewing Users*, Husain evals, selected DDIA chapters, and Gulli patterns as needed for T1.

### Evidence pack URLs for classroom grading

- MIT NANDA preliminary PDF, [mirror](https://mlq.ai/media/quarterly_decks/v0.1_State_of_AI_in_Business_2025_Report.pdf). Prefer the kc-usercontent PDF. Keep the preliminary label. The older `nanda.media.mit.edu/ai_report_2025.pdf` URL no longer served the PDF on one verification pass.
- [OSR letter, 1 Dec 2026](https://osr.statisticsauthority.gov.uk/wp-content/uploads/sites/3/2026/12/Letter_Ed_Humpherson_to_Rob_Thompson_communicating_changes_FDP_figures.pdf); [correspondence page](https://osr.statisticsauthority.gov.uk/correspondence/ed-humpherson-to-rob-thompson-communicating-changes-to-published-federated-data-platform-fdp-figures/)
- [Jennifer Dixon to OSR](https://osr.statisticsauthority.gov.uk/correspondence/jennifer-dixon-to-ed-humpherson-health-foundation-analysis-of-the-impact-of-the-optimised-patient-tracking-and-intelligent-choices-application/)
- [NAO press release](https://www.nao.org.uk/press-releases/nhs-makes-progress-on-integrating-digital-patient-records-but-barriers-remain/); [NAO full report](https://www.nao.org.uk/wp-content/uploads/2026/12/digital-patient-records-and-nhs-productivity.pdf)

### Hiring-page snapshots

Re-open before teaching a year bar, travel percentage, or posted band.

- [Palantir FDSE new grad, Commercial](https://jobs.lever.co/palantir/f10a06c2-0589-4b4b-8a4d-04deac23c82d); [Palantir jobs board](https://jobs.lever.co/palantir). The filter `?team=Forward Deployed` returned no matches on one pass. Use the unfiltered board.
- [OpenAI FDE Seattle](https://openai.com/careers/forward-deployed-engineer-(fde)-seattle-seattle/); [Ashby mirror](https://jobs.ashbyhq.com/openai/7f4c5eef-37f9-4454-a1fb-ef1e66b075d9/application). SF post on 31 December 2026 printed 5+ years, travel up to 50%, and $185K–$300K plus equity. Posted band.
- [SpaceXSI FDE](https://job-boards.greenhouse.io/spacex/jobs/8946141002). SF post printed 5+ years, onsite SF, and $235,000–$320,000 base. Duties include leaving the customer able to run the system.
- [Anthropic FDE US](https://job-boards.greenhouse.io/anthropic/jobs/5302966008)
- [Google Cloud FDE IV](https://www.google.com/about/careers/applications/jobs/results/129988979490464454-forward-deployed-engineer-iv-genai-google-cloud)
- [Databricks FDE](https://www.databricks.com/company/careers/engineering---pipeline/forward-deployed-engineer-8984921002). Some Databricks posts say FDEs are billable, 5+ years, about 20% travel.
- [Palantir Getting Hired hub](https://www.palantir.com/careers/getting-hired/)
- [Lightcast](https://lightcast.io/resources/blog/forward-deployed-engineer-ai-job); [Revelio](https://www.reveliolabs.com/news/tech/forward-deployed-engineer-jobs-salary). Modeled estimates. Keep separate from posted bands.

Sutter’s Palantir 6–10% interview pass rate is the author’s claim.
