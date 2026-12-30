# Practitioner skills, interviews, weeks, and pay snapshots

Snapshot, 30 December 2026. This file extends [03-skills-practice-and-interviews.md](03-skills-practice-and-interviews.md) and [04-labor-market-and-compensation.md](04-labor-market-and-compensation.md). Salaries are quoted from the pages as read. SEO interview and day-in-the-life pages are labeled secondary.

## Skill frequencies from postings

Bloomberry’s analysis of 1,000 FDE postings found Python in 66%, TypeScript in 35%, AI agents in 35%, LLM experience in 31%, AWS in 32%, Kubernetes in 14%, and Docker in 12%. Among postings that specified experience: 12% entry-level (0–2 years), 60% mid-level (3–5), 20% senior (6–8), and 8% staff+. [Bloomberry](https://bloomberry.com/blog/i-analyzed-1000-forward-deployed-engineer-jobs-what-i-learned/).

The unglamorous core remains data access, cleaning, and integration. Qureshi called data integration “the core of what the company does,” and described pilots where eight to twelve weeks were spent just getting data access. Constantin: “it’s not at all unusual for it to be easier to make a multi-million dollar sale than to get the data access necessary to actually deliver the finished software tool.” Sources: [Qureshi](https://nabeelqu.substack.com/p/reflections-on-palantir), [Constantin](https://sarahconstantin.substack.com/p/the-great-data-integration-schlep).

On the 2026 AI-FDE variant, the hard part is rarely the model. Het Trivedi, a Baseten FDE, split his time as 60% model performance, 20% software engineering, 10% sales, and 10% customer support, and described TensorRT, batching, and side-by-side benchmarking before a deal closed. [Trivedi](https://medium.com/@het.trivedi05/what-i-learned-as-a-forward-deployed-engineer-working-at-an-ai-startup-6046e0c7e1fe). Manas Verma’s LeadDev piece describes data ingestion, validation, reporting, and mapping a legacy system that had no data dictionary. [LeadDev](https://leaddev.com/career-development/the-reality-of-being-a-forward-deployed-engineer-fde).

Federal and defense work adds a distinct cluster. C3 AI’s federal FDE posting is full-time on-site at a disconnected on-prem deployment: debug Linux and Kubernetes without internet, apply offline patches, hold Secret clearance, $120,000–$158,000. Kamiwaza requires TS/SCI, RAG and agents on classified networks, Kubernetes, and RMF/ATO-ready handoff, $150,000–$250,000+. Sources: [C3 AI federal FDE](https://c3.ai/job-description?gh_jid=8886602002), [Kamiwaza](https://jobs.ashbyhq.com/kamiwaza/d7162a97-d35c-4073-bfd7-51da19ff344b).

## Soft skills practitioners emphasize

- Ramp: “always be scoping”; hiring weights drive, engineering fundamentals as a pass bar, customer empathy, and communication. [Ramp](https://engineering.ramp.com/post/forward-deployed-engineering)
- Palantir open-ended advice: articulate alternatives and trade-offs, then “deliver a functioning idea first, then expand it afterwards.” [Palantir](https://www.palantir.com/careers/getting-hired/navigating-open-ended-questions/)
- Mayan Menahem: answering a customer’s question perfectly can still miss the useful move, which is to ask why they asked it. [From SWE to FDE](https://itsmayan.substack.com/p/from-swe-to-fde)
- Constantin and Sanjay Saraf describe the same commercial sandwich: executive buy-in plus front-line rapport, used to get past middle-management and IT gatekeepers. [Saraf](https://writing.ssaraf.com/p/lessons-from-palantir-alums-about)
- Ted Mabrey: “You must hold yourself accountable to the end results of the customers business and try to act as if you are the CEO, but with zero authority.” [Mabrey](https://tedmabrey.substack.com/p/sorry-that-isnt-an-fde)
- McGrew warned that the easier failure than becoming a consulting firm is building what the customer asks for rather than what is actually valuable, because the engineer often talks to a CIO or sponsor rather than the operator. [YC](https://www.youtube.com/watch?v=Zyw-YA0k3xo)

## Week-in-the-life accounts

Palantir’s 2020 writeup is still the cleanest official day: design, write, and test workflows; configure Gotham; reserve time for comms; limit meetings by asking whether the discussion has to be a meeting. [Palantir FDSE day](https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1).

Current practitioner weeks look more meeting-heavy. Milos Mandic, an FDE at Lleverage, described a 50/50 week of meetings and building, ten parallel clients, and most conversations with business stakeholders rather than engineers. Startup FDEs often run many clients in parallel; Palantir and OpenAI FDEs typically go deep on one or two. [Mandic](https://newsletter.bigtechcareers.com/p/what-fdes-actually-do-all-week).

PostHog FDE Jon Su described the failure mode of starting every engagement from scratch and losing tribal knowledge. The team built a shared “FDE brain.” [PostHog](https://posthog.com/blog/what-fde-teams-get-wrong). Ramp intern Alex Noviello wrote that FDE requires technical flexibility, speed against customer deadlines, and turning a vague ask into an actionable feature. [Ramp internship](https://builders.ramp.com/post/fde-summer-internship).

Hour-by-hour “day in the life” pages on FDEInterviews, FDE Masters, and mohitgoyal.in are composites. mohitgoyal.in itself says the diary is built from job ads, not a practitioner log. Do not treat those pages as primary evidence.

## Interview loops

Palantir publishes a personalized loop: one or two phone interviews, then onsite. Competencies include writing good code, analyzing efficiency, navigating open-ended questions, solving technical problems, and working inside existing systems. Sources: [Getting hired](https://www.palantir.com/careers/getting-hired/), [phone interview](https://www.palantir.com/careers/getting-hired/the-phone-interview/), [writing good code](https://www.palantir.com/careers/getting-hired/writing-good-code/), [existing systems](https://www.palantir.com/careers/getting-hired/working-inside-existing-systems/).

Candidate and Blind reports add Palantir-specific rounds: coding, **decomposition** (a vague real-world problem broken into a practical v0), **learning** (pick up an unfamiliar API or invented language and implement against it), and hiring-manager behavioral. One Blind thread said the FDE loop is less technically deep than SWE because much of the work sits on Foundry, and that it includes a decomposition round plus a presentation round pitching a prototype from messy data. Sources: [Blind FDE process](https://www.teamblind.com/post/palantir-fde-interview-process-tk4cxolm), [Blind FDSE interview](https://www.teamblind.com/post/Palantir-FDSE-Interview-7jN1gwxw).

OpenAI’s reported loop, from candidate writeups: recruiter screen on why FDE, a take-home (often RAG/search with a video walkthrough), a live deep-dive on production AI, then onsite solution design, customer role-play, and behavioral. Treat as unofficial. [Gaijineer](https://gaijineer.co/openai-forward-deployed-engineer-interview-process).

Jack Gaul of Serval told Lenny he evaluates communication, product sense, and engineering, and that product sense is the hardest to judge. [Lenny](https://www.lennysnewsletter.com/p/inside-techs-fastest-growing-role).

SEO interview sites largely restate this pattern. The primary signals are Palantir’s own pages, Blind/Reddit candidate reports, and company job posts.

## Burnout and travel, from forums and practitioners

- Qureshi: FDEs were typically expected to work from the customer’s offices 3–4 days a week; cultural bias was “get on a plane first, ask questions later.”
- McCardel, as quoted in WSJ coverage: planes, three-star hotels, windowless conference rooms; customers often do not use what was built.
- Saraf: loved Palantir, but after about four years he did not date much, had no hobbies, and did not stay in one country long enough to make friends.
- 2016 Reddit throwaway: months of 80-hour weeks and all-nighters. [Reddit](https://www.reddit.com/r/cscareerquestions/comments/4o7hyi/working_at_palantir/)
- 2018 London throwaway: told on Wednesday to fly to the US on Friday, then extended three more weeks. [Reddit](https://www.reddit.com/r/cscareerquestionsEU/comments/85l0mm/palantir_london_fdse_bait_and_switch/)
- 2024 cleared FDSE on Reddit: hours average around 45, with more two-week grinds than typical SWE; travel of a week or two per quarter, high team variance.
- Mandic: most clients have his phone number; a real escalation can land as a WhatsApp at 9pm on a Sunday.

On-call is unevenly documented. C3 AI’s federal posting is essentially an on-site SRE job for a disconnected platform.

## Career progression

Palantir historically used a flat title structure. Qureshi wrote that everyone had the FDE title, with a handful of Directors and the CEO. Ramp uses the software-engineering ladder for FDEs; junior FDEs focus on execution and senior/staff FDEs become hybrid PMs and engineers. Anjor Kanekar said Palantir FDEs grew into leading product orgs, managing verticals, growing large accounts, or remaining expert ICs.

Exits cluster around founding, product, deployment leadership, and a return to product engineering. Rahul Agarwal called the role “founder school” because of radical accountability, and named FDE leadership and COO/chief-of-staff as non-founder paths. Medplum’s mantra, quoted by Agarwal: “it’s not our fault, but it is our problem.” [Agarwal](https://www.fdehub.org/p/product-management-without-product). Dongying Zhou described the reverse move: after more than a year as an FDE she switched to SWE because FDE work gave breadth without deep codebase understanding. [ActionIQ](https://medium.com/actioniq-tech/transitioning-from-field-to-engineering-73287cf0dd14). Orosz warned that after a few years hiring managers may read the resume as a customer-facing track. [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/is-the-fde-role-becoming-less-desirable).

Serguei Balanovich: “FDEs are great for your messiest accounts and your hardest problems. They shouldn’t be your product activation strategy or how you scale.” [LinkedIn](https://www.linkedin.com/posts/sbalanovich_as-a-former-palantir-fde-im-going-to-be-activity-7523859130722394112-slqj).

## Junior vs senior

Public leveling is thinner than SWE leveling. OpenAI asks for 5+ years including customer-facing work. Anthropic asks for 4+ years. Palantir hires FDSEs with 1+ years post-college experience, and new grads separately. Ramp pairs a few new grads with senior FDEs in pods.

Practical split: juniors execute scoped work and escalate. Seniors own a deployment end to end, run executive readouts, decide when to hack versus generalize, and are trusted with at-risk accounts. Staff/lead FDEs own a portfolio, set playbooks, and mentor. Community leveling guides are frameworks, not employer standards.

## Compensation snapshots, 30 December 2026

Public numbers disagree because they measure different things.

| Source | Figure | Notes |
| --- | --- | --- |
| Levels.fyi HTML, 30 Dec 2026 | Median U.S. FDE total compensation $230,000 | Self-reported TC |
| Levels.fyi markdown snapshot, same day | Median $232,500 from 181 salaries | $2,500 discrepancy vs HTML |
| Levels.fyi Palantir FDE, updated 23 Dec 2026 | Median $232,500 | Self-reported |
| Glassdoor U.S. FDE, 8 Oct 2026 | Median total pay $141,000; most likely $107,000–$187,000; 701 salaries | Model estimate; do not average with Levels.fyi |
| Glassdoor Palantir FDE, 8 Oct 2026 | Median $249,000; range $205,000–$309,000; 442 salaries | Headline median; FAQ averages on the same page are inconsistent |
| Indeed U.S. FDE, 21 Dec 2026 | Average base $177,405; range $114,535–$274,783; 3.5k posting salaries | Posted/estimated base |
| Bloomberry | Median disclosed base $173,816 | 2025 postings |
| FWDJobs, 29 Dec 2026 | Posted base $152,000–$219,000; midpoint $184,000; 209 U.S. postings | New grad midpoint $140,000; senior $207,000; staff/principal $250,000 |
| FDE Notes, 30 Dec 2026 | Median published range $190,000–$265,000; midpoint median $230,000; 361 U.S. ranges | Secondary tracker |

Sources: [Levels.fyi](https://www.levels.fyi/t/software-engineer/title/forward-deployed-engineer), [Levels.fyi markdown](https://www.levels.fyi/t/software-engineer/title/forward-deployed-engineer.md), [Levels.fyi Palantir](https://www.levels.fyi/companies/palantir/salaries/software-engineer/title/forward-deployed-engineer), [Glassdoor](https://www.glassdoor.com/Salaries/forward-deployed-engineer-salary-SRCH_KO0,25.htm), [Glassdoor Palantir](https://www.glassdoor.com/Salary/Palantir-Technologies-Forward-Deployed-Engineer-Salaries-E236375_D_KO22,47.htm), [Indeed](https://www.indeed.com/career/forward-deployed-engineer/salaries), [FWDJobs](https://fwdjobs.com/salary/), [FDE Notes](https://fdenotes.com/salaries/).

Forum anecdotes are not market medians. Blind, Feb 2023: Palantir new-grad FDE TC $220k. Reddit, Nov 2024: cleared Palantir FDSE said expect $150–200k base and $50–150k RSUs per year.

## What former FDEs wish they had learned

Get data access before promising a demo. Ask why before building the requested feature. Learn the customer’s vocabulary. Admit what you do not know. Write down what happened so the next engagement starts further along. Treat productization as a separate skill from field hacking. Constantin said she was humbled by how hard it is to see the whole picture of a customer organization. Verma wrote that he had to unlearn the idea that not knowing something was shameful. Menahem wrote that the instinct to start solving immediately is the habit that holds engineers back in FDE work.

## Curriculum implication

A skills module should include data-access politics, decomposition interviews, a customer week that is half meetings, and a pay-literacy exercise that shows why Glassdoor, Levels.fyi, Indeed, and posted ranges cannot be averaged into one “FDE salary.”
