# Practitioner skills, interviews, weeks, and pay snapshots

Snapshot, 30 December 2026. This file extends [03-skills-practice-and-interviews.md](03-skills-practice-and-interviews.md) and [04-labor-market-and-compensation.md](04-labor-market-and-compensation.md). Salaries are quoted from the pages as read. SEO interview and day-in-the-life pages are labeled secondary.

## Skill frequencies from postings

Bloomberry’s analysis of 1,000 FDE postings, last updated 25 January 2026, found Python in 66%, TypeScript in 35%, AI agents in 35%, LLM experience in 31%, AWS in 32%, GCP in 22%, Azure in 18%, Kubernetes in 14%, and Docker in 12%. Working directly with customers appeared in 55% of posts; building and deploying AI/ML systems in 37%; integrating systems/APIs in 32%. Among postings that specified experience: 12% entry-level (0–2 years), 60% mid-level (3–5), 20% senior (6–8), and 8% staff+. The live page also prints: 68% of roles require travel; 47% explicitly require customer-facing ability; median disclosed salary $173,816; 70% mention equity; 8% mention OTE; 0% quota-carrying. The analysis focuses on “Builder FDE,” which the author estimates at 60% of jobs. The page does not state the collection window or how duplicates were handled. It does **not** print the 39% adaptability / 34% collaboration / 30% communication figures that some secondary sites attribute to it. This is a January 2026 update of a 2025 sample, not a 30 December 2026 census. [Bloomberry](https://bloomberry.com/blog/i-analyzed-1000-forward-deployed-engineer-jobs-what-i-learned/)

The unglamorous core remains data access, cleaning, and integration. Qureshi called data integration “the core of what the company does,” and described pilots where eight to twelve weeks were spent just getting data access. Constantin: “it’s not at all unusual for it to be easier to make a multi-million dollar sale than to get the data access necessary to actually deliver the finished software tool.” Sources: [Qureshi](https://nabeelqu.substack.com/p/reflections-on-palantir), [Constantin](https://sarahconstantin.substack.com/p/the-great-data-integration-schlep).

On the 2026 AI-FDE variant, the hard part is rarely the model. Het Trivedi’s Medium post of 2 June 2024 split his Baseten FDE time as 60% model performance, 20% software engineering, 10% sales, and 10% customer support. The Baseten blog version, last updated 2 November 2026, uses a different split: 75% software engineering and model optimization, 15% technical consulting and solution design, 10% customer relationship management. Teach the disagreement. Both versions describe TensorRT, cold-start caching, and side-by-side benchmarking. Baseten customers are ML engineers, so this coding share is not a universal FDE split. [Medium](https://medium.com/@het.trivedi05/what-i-learned-as-a-forward-deployed-engineer-working-at-an-ai-startup-6046e0c7e1fe), [Baseten](https://www.baseten.co/blog/what-i-learned-as-a-forward-deployed-engineer-working-at-an-ai-startup/). Manas Verma’s LeadDev piece describes data ingestion, validation, reporting, and mapping a legacy system that had no data dictionary. [LeadDev](https://leaddev.com/career-development/the-reality-of-being-a-forward-deployed-engineer-fde).

Federal and defense work adds a distinct cluster. C3 AI’s federal FDE posting is full-time on-site at a disconnected on-prem deployment: debug Linux and Kubernetes without internet, apply offline patches, hold Secret clearance, $120,000–$158,000. Kamiwaza requires TS/SCI, RAG and agents on classified networks, Kubernetes, and RMF/ATO-ready handoff, $150,000–$250,000+. Sources: [C3 AI federal FDE](https://c3.ai/job-description?gh_jid=8886602002), [Kamiwaza](https://jobs.ashbyhq.com/kamiwaza/d7162a97-d35c-4073-bfd7-51da19ff344b).

## Soft skills practitioners emphasize

- Ramp: “always be scoping”; hiring weights drive, engineering fundamentals as a pass bar, customer empathy, and communication. [Ramp](https://engineering.ramp.com/post/forward-deployed-engineering)
- Palantir open-ended advice: articulate alternatives and trade-offs, then “deliver a functioning idea first, then expand it afterwards.” [Palantir](https://www.palantir.com/careers/getting-hired/navigating-open-ended-questions/)
- Mayan Menahem: answering a customer’s question perfectly can still miss the useful move, which is to ask why they asked it. [From SWE to FDE](https://itsmayan.substack.com/p/from-swe-to-fde)
- Constantin and Sanjay Saraf describe the same commercial sandwich: executive buy-in plus front-line rapport, used to get past middle-management and IT gatekeepers. [Saraf](https://writing.ssaraf.com/p/lessons-from-palantir-alums-about)
- Ted Mabrey: “You must hold yourself accountable to the end results of the customers business and try to act as if you are the CEO, but with zero authority.” [Mabrey](https://tedmabrey.substack.com/p/sorry-that-isnt-an-fde)
- Paden Gayle, Notion FDE, Business Insider, 21 November 2026: the job is a mix of software engineering and consulting; interviews often include a decomposition round or a three-to-four-hour take-home. First-person account. [Business Insider](https://www.businessinsider.com/ex-googler-forward-deployed-engineer-job-2026-11)
- McGrew warned that the easier failure than becoming a consulting firm is building what the customer asks for rather than what is actually valuable, because the engineer often talks to a CIO or sponsor rather than the operator. [YC](https://www.youtube.com/watch?v=Zyw-YA0k3xo)

## Week-in-the-life accounts

Palantir’s 2020 writeup is still the cleanest official day: design, write, and test workflows; configure Gotham; reserve time for comms; limit meetings by asking whether the discussion has to be a meeting. [Palantir FDSE day](https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1).

Current practitioner weeks look more meeting-heavy. Milos Mandic, an FDE at Lleverage, described a 50/50 week of meetings and building, ten parallel clients, and most conversations with business stakeholders rather than engineers. Startup FDEs often run many clients in parallel; Palantir and OpenAI FDEs typically go deep on one or two. [Mandic](https://newsletter.bigtechcareers.com/p/what-fdes-actually-do-all-week).

PostHog FDE Jon Su, 10 December 2026, described the failure mode of starting every engagement from scratch and losing tribal knowledge. The team built a shared “FDE brain”: a Git repo of Markdown that people and agents can query. Knowledge climbs from customer question to reference, lesson, playbook, then agent skill. A second similar audit ran 3× faster. Field work became product changes, including flag-creation intents, an iOS SDK race fix, Wizard audit subcommands, and a bot-detection fix. [PostHog](https://posthog.com/blog/what-fde-teams-get-wrong). Ramp intern Alex Noviello wrote that FDE requires technical flexibility, speed against customer deadlines, and turning a vague ask into an actionable feature. [Ramp internship](https://builders.ramp.com/post/fde-summer-internship).

Som Nath, 19 July 2026, described a week rhythm: Monday discovery on site; Tuesday and Wednesday build behind a feature flag; Thursday demo; Friday fold the result into the platform. “If Friday doesn't happen, the week was consulting.” Every field request is triaged as no, already configuration, a connector, or a platform capability. Rules: no tenant names in code; every field change needs a second tenant in mind; eval cases are the real deliverable. Employer is not named on the page. [Nath](https://som.fyi/blog/forward-deployed)

sotaheavymetal21, an AI Shift FDE, published one real week on 21 December 2026: three clients in hotel, design, and construction. Time is planned backward from the next customer meeting. A dashboard he built was deprioritized after the demo. In-person visits surfaced reactions online calls missed. CS owns PM, relationship, and contract; the FDE owns architecture through infra. The team is standardizing Terraform, CI/CD, production access, and vulnerability response because each FDE otherwise builds differently. Closing line: building got faster with AI; trust remained the constraint. He notes the weekday time bands are approximate. [Zenn](https://zenn.dev/aishift/articles/5cab2e193ebabe)

Kanav Bhatnagar, Rippling senior FDE, told Business Insider on 22 March 2026 that his primary job is listening to customers, and that he spends roughly equal time coding and working with core product teams. Context-switching is the skill. He used consulting-style interview questions to prepare. [Business Insider](https://www.businessinsider.com/hottest-job-ai-forward-deployed-engineer-skills-need-2026-3)

Named accounts disagree on shape. Palantir classic: deep embed, one customer, Echo+Delta pair. Ramp: lifecycle unblocking of largest customers. Lleverage: ten parallel clients, 50/50 meetings and building. Cresta: short trips, 2–4 projects, evals required. PostHog: remote/async, automation, knowledge compounding. Baseten: high engineering share because customers are ML engineers. Do not collapse these into one “typical FDE week.”

## Additional 2026 practitioner accounts

These pages were re-opened on 30 December 2026. Outcome numbers are author- or company-reported.

**Lukas Marquardt**, 5 December 2026: sixteen months as a Palantir FDE in Abu Dhabi after a Munich offer moved. Three implementations, including air-gapped sites. He defines the job as owning the customer’s outcome by turning what operators actually do into production software inside the customer’s environment. He writes that there is very little hand-holding. A multimedia pipeline figure of about 50× realtime is his own. He said he would leave Palantir on 18 December 2026 for Ode with Anthropic in Dubai. [Marquardt](https://www.lukasmarquardt.com/writing/forward-deployed/)

**Niles Lawrence**, 4 January 2026: five-plus years on FDE teams at Palantir and Sierra. “Professional services deliver scope. Forward deployed engineering teams operate as a high-leverage extension of the customer’s team to deliver outcomes.” Factory-floor discovery in Toledo; shadowing before requirements. A 50%+ excess-inventory reduction is his field example, not an audited case. He dates Palantir’s popularizing of the role to the early 2010s; that conflicts with the origin record. [Lawrence](https://nileslawrence.substack.com/p/building-the-delta-fde-is-not-professional)

**Apoorv Agrawal**, with Cobi Blumenfeld-Gantz, 16 October 2024: Palantir FDE 2013–2017 on the commercial side. Physical-world constraints: ships rocking servers unplugged; weekly hard-drive inventories at a FOB. “If we hadn’t been physically present, we wouldn’t have known to solve these problems.” Culture essay more than a week-in-the-life. The $5 million median ACV line cites Meritech; it was not independently rechecked here. [Agrawal](https://tailwinds.substack.com/p/palantir-the-founder-foundry)

**Amandeep Khurana**, Product School, 2 September 2026: Member of Technical Staff leading part of Anthropic FDE. He says Anthropic is not the pioneer and is adapting Palantir’s model. Professional services exchange time for money; FDE aligns on an outcome. Every engagement should produce product feedback and a blueprint or playbook. Intake filters: mission, first-of-a-kind, product signal. Commercials are not the only lens. He also said Microsoft did related field work decades ago. [Khurana](https://productschool.com/resources/product-podcast/amandeep-khurana-anthropic-building-and-selling)

**Anthropic Notes from the Field.** Agent playbook, 7 December 2026: five phases and 13 steps from use-case intake to sustain; production shadow mode; most of the delay is the work around the agent. Infrastructure note, 14 December 2026: of 15 FDEs asked about recent deployments, 14 said the needed infrastructure was not in place when work began; data access took about five months on one project; production MCP servers took about two on another. Team-authored field notes. [Agent playbook](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents), [Infrastructure](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build), [Code modernization](https://claude.com/resources/articles/how-to-prepare-for-ai-driven-code-modernization-projects)

**Eoin Boylan**, Towards AI, 30 October 2026: OpenAI Head of FDE for EMEA. Reported speech, not a first-person transcript. His team focuses on model intelligence gaps and missing product capabilities; DeployCo scales existing capabilities. The recap says the team now rarely fine-tunes for individual tasks because base models keep overtaking that work, and that some delivery teams shrank from six engineers plus a lead toward two engineers plus a lead. Towards AI also runs an FDE consultancy. [Towards AI](https://towardsai.com/p/machine-learning/tai-228-ai-roi-beyond-labs-revenue-our-interview-with-openais-eoin-boylan)

**Issei Nakamura**, Google Cloud Japan, 23 December 2026: FDE sits in GTM as a software engineer. Unlike his prior Field Solutions Architect role, FDEs can submit code into ADK and Google Cloud products, including spreadsheet artifacts, pass@k evals, and MCPToolset. Work includes harness engineering, eval pipelines, LiteLLM gateway debugging, and handover. Japanese original. [Zenn](https://zenn.dev/google_cloud_jp/articles/ddee2b440b5eff)

**Mohamed F. Ahmed**, July 2026 Field Notes: AWS-side practitioner reading of the FDE launch. “If it doesn’t leave the customer more capable than it found them, it isn’t FDE.” Short dispatches. Production-rate figures disagree across his own pages; treat as his claim. [Leave-behind](https://mohamedfahmed.com/field-notes/the-leave-behind-principle/)

**Amaan Ul Haq Siddiqui**, 31 October 2026: infrastructure FDE work plus agents. “The honest surprise was how little of the work was the agent itself.” Discovery, security review, handover, least-privilege tool roles, evals. The page does not name a current FDE employer. Same author as the SSRN preprint already in this corpus. [Siddiqui](https://amaanx86.github.io/blog/forward-deployed-engineer-what-transfers/)

**Kevin Shatzkamer**, Microsoft Frontier Company, 17 December 2026: “An agent built from the process as written automates a version of the work nobody performs.” “If the second use case costs as much as the first, you’ve built a project rather than a capability.” Operating-model essay. [Microsoft](https://devblogs.microsoft.com/microsoft-frontier-company-engineering/transformation-capacity-ai-pilot-to-production/)

**Molly Nagamuthu**, Databricks Principal FDE, 19 November 2026: four patterns for placing agents beside deterministic controls in regulated industries. “The agent can investigate the control. It cannot become the control.” Architecture from the field. [Databricks](https://www.databricks.com/blog/ai-architecture-patterns-regulated-industries)

**Malik Ismail**, Glean, FDE Hub interview, 1 December 2026: FDE team of four deployed PMs and four deployed engineers, all ex-founders. SOWs define the problem and the success metrics, not the build. Intake includes a $50–100 million problem and new platform capability. “Our goal is not to build a thousand-person forward deployed company.” [FDE Hub](https://www.fdehub.org/p/define-the-problem-not-the-build)

**Matthew Wong**, Tennr, 17 August 2026: a month into an account, feature requests had crossed thirty. Shipping every request did not converge. The useful questions were frequency, tradeoff, and who else the change touches. [Wong](https://mattwong8.substack.com/p/the-spine-and-the-sprawl)

**Hou Chia**, 17 December 2026: first six months as an FDE automating healthcare back-office work. Employer not named. Operators grade the automation before it can write. Shadow mode against what people actually did. “If only you can run it, it isn’t done.” Names, numbers, and dates from the work are withheld. [Chia](https://prompt-deploy.beehiiv.com/p/7-lessons-from-my-first-six-months-as-an-fde)

**Jiabin Lu**, 12 December 2026: moved from engineering management to FDE at a public SaaS company. Employer not named. Daily use of the customer’s own product. “Going over and never coming back is outsourcing.” Distinguishes model-lab FDE from productized-SaaS configure/deploy/customize work. Repeats Lenny’s 400% / 1,500 figures and tells readers to take them with a grain of salt. [Lu](https://jiabinlu.substack.com/p/the-engineers-next-job-ferryman)

**Rahul Tayal**, 2 January 2026: temporary rotation from product engineering that became an FDE function. Weekly FDE syncs as the productization mechanism: when three or four FDEs independently built solutions that looked 90% similar, the product needed to evolve. Employer not named. [Tayal](https://rtayal.substack.com/p/the-accidental-forward-deployed-engineer)

**Craig A. Stueber**, 9 September 2026: Lead FDE inside a large regulated healthcare organization. The page does not name the employer. The job is a sequence of settlements about where machine output stops and human judgment resumes. “The decision survives. The reasoning does not.” [Stueber](http://craigstueber.com/blog/the-decisions-nobody-writes-down)

**Phil Spaans**, Freeday, 8 September 2026: junior FDE in the Netherlands. Time goes to configuring the product until it fits one organisation. The implementation lead owns the customer relationship. Closer to implementation than Palantir Delta work. Company blog. [Freeday](https://www.freeday.ai/blog-posts/forward-deployed-engineer)

**Paden Gayle**, Notion founding FDE, handbook page: “The job is not writing software. The job is standing in the gap between software that works in a demo and a customer whose reality it was never built for.” “A deployment that depends on you is a deployment that failed.” His $216,000 median posted salary is from 109 listings on his own board, not a market census. [Gayle](https://padengayle.com/what-is-a-forward-deployed-engineer)

**Harvey Legal Engineers.** Imene Hamdi-Cherif, 24 November 2026: domain seat for former lawyers. Listening first; building agents with the customer. Not a software-engineering FDE. [Harvey](https://www.harvey.ai/blog/how-listening-steers-my-work-legal-engineering)

Hour-by-hour “day in the life” pages on FDEInterviews, FDE Masters, mohitgoyal.in, Vibe Engines, and FDE Council are composites. mohitgoyal.in itself says the diary is built from job ads, not a practitioner log. Vibe Engines says its calendar is a composite with authored examples. Do not treat those pages as primary evidence.

## Interview loops

Palantir publishes a personalized loop: one or two phone interviews, then onsite. Competencies include writing good code, analyzing efficiency, navigating open-ended questions, solving technical problems, and working inside existing systems. There is no official page titled “decomposition.” Sources: [Getting hired](https://www.palantir.com/careers/getting-hired/), [phone interview](https://www.palantir.com/careers/getting-hired/the-phone-interview/), [writing good code](https://www.palantir.com/careers/getting-hired/writing-good-code/), [existing systems](https://www.palantir.com/careers/getting-hired/working-inside-existing-systems/), [open-ended questions](https://www.palantir.com/careers/getting-hired/navigating-open-ended-questions/).

Candidate and Blind reports add Palantir-specific rounds: coding, **decomposition** (a vague real-world problem broken into a practical v0), **learning** (pick up an unfamiliar API or invented language and implement against it), and hiring-manager behavioral. One Blind thread said the FDE loop is less technically deep than SWE because much of the work sits on Foundry, and that it includes a decomposition round plus a presentation round pitching a prototype from messy data. A December 2025 Reddit FDSE US Government report described recruiter call, coding screen, Decomp, Learning, then hiring manager. Sources: [Blind FDE process](https://www.teamblind.com/post/palantir-fde-interview-process-tk4cxolm), [Blind FDSE interview](https://www.teamblind.com/post/Palantir-FDSE-Interview-7jN1gwxw), [Reddit FDSE USG](https://www.reddit.com/r/csMajors/comments/1plags8/palantir_fdse_full_interview_loop_process/).

OpenAI’s official guide is company-wide: skills assessment that may be pair coding, take-home, or a technical test, then finals of 4–6 hours. [OpenAI interview guide](https://openai.com/interview-guide/). Candidate writeups describe an FDE-shaped loop: recruiter screen on why FDE, a take-home (often RAG/search with a video walkthrough), a live deep-dive on production AI, then onsite solution design, customer role-play, and behavioral. Treat as unofficial. [Gaijineer](https://gaijineer.co/openai-forward-deployed-engineer-interview-process). Blind comments on OpenAI/Anthropic FDE loops are similarly unofficial and do not always distinguish FDE from AI Deployment Engineer.

Other 2026 candidate reports, all unofficial and often single accounts:

- Anthropic FDE onsite, June 2026: motivation/culture, dataset analysis, project presentation, cross-functional collaboration, SQL. [Reddit](https://www.reddit.com/r/OfferEngineering/comments/1upc38m/anthropic_jun_2026_forward_deployed_engineerfde/)
- Google FDE, 2026: architecture or agent-design round plus coding; Glassdoor reports also mention evaluation and observability. [Blind L4](https://www.teamblind.com/post/fde-interview-experience-at-google-l4-jk0sa3y6), [Glassdoor](https://www.glassdoor.co.uk/Interview/Google-Forward-Deployed-Engineer-Interview-Questions-EI_IE9079.0,6_KO7,32.htm)
- Databricks FDE, October 2026: pairing screen, hiring manager, then a multi-round onsite including architecture, AI-allowed coding, ML system design, and customer behavioral. [Glassdoor](https://www.glassdoor.co.uk/Interview/Databricks-Forward-Deployed-Engineer-Interview-Questions-EI_IE954734.0,10_KO11,36.htm)
- Snowflake FDE: take-home agent build or case covering RAG, LLM evaluation, and trade-offs. Reports conflict on round count. [Glassdoor](https://www.glassdoor.com.au/Interview/Snowflake-Forward-Deployed-Engineer-Interview-Questions-EI_IE928471.0,9_KO10,35.htm)
- Ramp FDE: tech screens then onsite; situational questions about customer pain. [Taro](https://www.jointaro.com/interviews/companies/ramp/experiences/forward-deployed-engineer-united-states-november-12-2025-no-offer-positive-3c59378d/)
- ClickHouse Japan Senior FDE, live 30 December 2026: recruiter call, hiring manager, 3–4 hour take-home, 90-minute live SQL session without AI tools, then solutions-architecture and VP of Support Services conversations. France sibling: 1.5 hour SQL take-home and a live SQL session without AI tools. [ClickHouse Japan](https://jobs.ashbyhq.com/clickhouse/c90e381e-b407-42c7-ae1b-6d2af457ced9), [ClickHouse France](https://jobs.ashbyhq.com/clickhouse/34f9f534-67af-46ff-89a9-b3e0dece6a85)
- Provectus FDE, live 30 December 2026: recruiter interview, 30-minute technical-leader intro, 1.5-hour live building session that expects AI use, soft-skills interview, offer discussion. [Provectus FDE](https://jobs.lever.co/provectus/5c0f91d1-9a44-49db-a3a8-248bb0522074)

No employer in this set publishes a complete FDE-specific round list except Palantir’s competency guides, which still omit “decomposition” as a named round. ClickHouse and Provectus job posts do publish their own FDE hiring steps.

Jack Gaul of Serval told Lenny he evaluates communication, product sense, and engineering, and that product sense is the hardest to judge. [Lenny](https://www.lennysnewsletter.com/p/inside-techs-fastest-growing-role).

SEO interview sites largely restate this pattern. The primary signals are Palantir’s own pages, Blind/Reddit candidate reports, and company job posts.

## Burnout and travel, from forums and practitioners

- Qureshi: FDEs were typically expected to work from the customer’s offices 3–4 days a week; cultural bias was “get on a plane first, ask questions later.”
- McCardel, as quoted in the live WSJ article of 12 March 2026: planes, three-star hotels, windowless conference rooms; “It’s not glamorous”; customers often do not use what was built. [WSJ](https://www.wsj.com/cio-journal/the-hottest-job-in-tech-isnt-very-glamorous-dc29ab3e)
- Saraf: loved Palantir, but after about four years he did not date much, had no hobbies, and did not stay in one country long enough to make friends.
- 2016 Reddit throwaway: months of 80-hour weeks and all-nighters. [Reddit](https://www.reddit.com/r/cscareerquestions/comments/4o7hyi/working_at_palantir/)
- 2018 London throwaway: told on Wednesday to fly to the US on Friday, then extended three more weeks. [Reddit](https://www.reddit.com/r/cscareerquestionsEU/comments/85l0mm/palantir_london_fdse_bait_and_switch/)
- 2024 cleared FDSE on Reddit: hours average around 45, with more two-week grinds than typical SWE; travel of a week or two per quarter, high team variance.
- Mandic: most clients have his phone number; a real escalation can land as a WhatsApp at 9pm on a Sunday.
- McCardel: a true FDE culture has to accept “burnt-out husks of FDEs,” overlapping wasted work, and pilots with “literally negative infinity” margins. Hex does not have FDEs. [McCardel](https://www.barry.ooo/posts/fde-culture)
- Kanekar: he burnt out managing a large team. “With two more [deployments] on top, I'd have had too much in my head.” [FDE is not a role](https://anjor.xyz/writing/2026/11/18/fde-is-not-a-role/)
- Nath: context switching, absorbing frustration, scarce deep work, fuzzy career path.
- HN 2017: one anonymous FDE claimed a ~50-hour average over two years; others described sweatshop hours. Hours are team-dependent.
- LeadDev, 23 July 2026: Piotr Kraus said constant travel makes FDE work susceptible to burnout earlier than other roles. Opinion, not a measured rate. [LeadDev](https://leaddev.com/career-development/the-rise-of-the-forward-deployed-engineer-fde)
- Colin Jarvis, reported 15 August 2026: OpenAI FDEs are generally told to expect about 50% of time on site; some UAE and Japan seats around 80%. Employer-reported practice. [Engineering Leadership](https://newsletter.eng-leadership.com/p/inside-openais-forward-deployed-engineer)
- No published FDE burnout, attrition, or tenure rate was found.

On-call is unevenly documented. C3 AI’s federal posting is essentially an on-site SRE job for a disconnected platform.

## Career progression

Palantir historically used a flat title structure. Qureshi wrote that everyone had the FDE title, with a handful of Directors and the CEO. Ramp uses the software-engineering ladder for FDEs; junior FDEs focus on execution and senior/staff FDEs become hybrid PMs and engineers. Anjor Kanekar said Palantir FDEs grew into leading product orgs, managing verticals, growing large accounts, or remaining expert ICs.

Exits cluster around founding, product, deployment leadership, and a return to product engineering. Rahul Agarwal called the role “founder school” because of radical accountability, and named FDE leadership and COO/chief-of-staff as non-founder paths. Medplum’s mantra, quoted by Agarwal: “it’s not our fault, but it is our problem.” [Agarwal](https://www.fdehub.org/p/product-management-without-product). Dongying Zhou described the reverse move: after more than a year as an FDE she switched to SWE because FDE work gave breadth without deep codebase understanding. [ActionIQ](https://medium.com/actioniq-tech/transitioning-from-field-to-engineering-73287cf0dd14). Orosz warned that after a few years hiring managers may read the resume as a customer-facing track. [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/is-the-fde-role-becoming-less-desirable).

Serguei Balanovich: “FDEs are great for your messiest accounts and your hardest problems. They shouldn’t be your product activation strategy or how you scale.” [LinkedIn](https://www.linkedin.com/posts/sbalanovich_as-a-former-palantir-fde-im-going-to-be-activity-7523859130722394112-slqj).

## Junior vs senior

Public leveling is thinner than SWE leveling. Live 30 December 2026 posts: OpenAI FDE asks for 5+ years including customer-facing work. Anthropic US FDE asks for 4+ years; Paris/Munich posts reviewed in this pass asked for 8+ years. Google Cloud US FDE III asks for 5 years; FDE IV for 8. AWS asks for 3+ years of non-internship SDE experience. Databricks AI FDE says the role is not intended for internship, new graduate, or entry-level applicants. Snowflake Frontier FDE asks for 3+ years; Senior 8+; Staff 10+. Ramp prefers 3+ years. Palantir hires FDSEs with 1+ years post-college experience, and new grads separately. Among the nine employers checked, Palantir is the only one with a clearly live new-grad FDE track. Ramp pairs a few new grads with senior FDEs in pods.

Practical split: juniors execute scoped work and escalate. Seniors own a deployment end to end, run executive readouts, decide when to hack versus generalize, and are trusted with at-risk accounts. Staff/lead FDEs own a portfolio, set playbooks, and mentor. Community leveling guides are frameworks, not employer standards.

## Compensation snapshots, 30 December 2026

The authoritative pay discussion, including Lightcast, Revelio, LinkedIn, and Levels.fyi’s 30 December headline of $230,000, is in [04-labor-market-and-compensation.md](04-labor-market-and-compensation.md). H-1B LCA extracts, official occupational wages, and international aggregator snapshots are in [22-compensation-source-triangulation.md](22-compensation-source-triangulation.md). The table below is retained as a dated practitioner snapshot. Public numbers disagree because they measure different things. Levels.fyi’s same-day FAQ also mentioned $320,000; prefer the $230,000 headline and treat the page as self-reported.

| Source | Figure | Notes |
| --- | --- | --- |
| Levels.fyi HTML, 30 Dec 2026 | Median U.S. FDE total compensation $230,000 | Self-reported TC |
| Levels.fyi markdown snapshot, same day | Median $230,000 from 182 salaries | Matches the HTML headline on this read. An earlier same-day markdown snapshot had listed $232,500 from 181 salaries. |
| Levels.fyi Palantir FDE, updated 23 Dec 2026 | Median $232,500 | Self-reported |
| Glassdoor U.S. FDE, 8 Oct 2026 | Median total pay $141,000; most likely $107,000–$187,000; 701 salaries | Model estimate; do not average with Levels.fyi |
| Glassdoor Palantir FDE, 8 Oct 2026 | Median $249,000; range $205,000–$309,000; 442 salaries | Headline median; FAQ averages on the same page are inconsistent |
| Indeed U.S. FDE, 21 Dec 2026 | Average base $177,405; range $114,535–$274,783; 3.5k posting salaries | Posted/estimated base |
| Bloomberry | Median disclosed base $173,816 | 2025 postings |
| FWDJobs, 29 Dec 2026 | Posted base $152,000–$219,000; midpoint $184,000; 209 U.S. postings | New grad midpoint $140,000; senior $207,000; staff/principal $250,000 |
| FDE Notes, 30 Dec 2026 | Median published range $190,000–$265,000; midpoint median $230,000; 361 U.S. ranges | Secondary tracker |

Sources: [Levels.fyi](https://www.levels.fyi/t/software-engineer/title/forward-deployed-engineer), [Levels.fyi markdown](https://www.levels.fyi/t/software-engineer/title/forward-deployed-engineer.md), [Levels.fyi Palantir](https://www.levels.fyi/companies/palantir/salaries/software-engineer/title/forward-deployed-engineer), [Glassdoor](https://www.glassdoor.com/Salaries/forward-deployed-engineer-salary-SRCH_KO0,25.htm), [Glassdoor Palantir](https://www.glassdoor.com/Salary/Palantir-Technologies-Forward-Deployed-Engineer-Salaries-E236375_D_KO22,47.htm), [Indeed](https://www.indeed.com/career/forward-deployed-engineer/salaries), [FWDJobs](https://fwdjobs.com/salary/), [FDE Notes](https://fdenotes.com/salaries/).

Forum anecdotes are not market medians. Blind, Feb 2023: Palantir new-grad FDE TC $220k. Reddit, Nov 2024: cleared Palantir FDSE said expect $150–200k base and $50–150k RSUs per year.

## Productization, from named operators

Vinoo Ganesh, Latent Space, 12 September 2026: in 2013 a Palantir transaction store called Phoenix behaved as specified until it ran against a bank’s production data. A blank timestamp fell through to epoch; retention logic requested about 2.3 million keyspaces; Cassandra would have needed about 14 TB of RAM. “What we had never done was stand inside the building while the system ran against their production data.” Later Parquet story: a data-quality engineer blocked CSV-to-Parquet for a year because she eyeballed CSVs on a Windows laptop and Parquet had no viewer. They built a viewer that night; she approved in two days; pipeline time fell from about 17 hours to about 2. “Every shortcut you ship becomes something you own,” from a groovy script named `vinoo.groovy` that was still running a year later. “The engineers who mattered weren't the ones who shipped the most for customers, but the engineers who came back and changed what we built.” [Latent Space](https://latent.space/p/forward-deployed-engineer-best-practices/)

Matthew Blau, Baseten, updated 3 November 2026: FDE sits in engineering and expands the product’s perimeter. North star: 70% of what FDE builds gets integrated into the product. The remaining 30% is the cost of operating in a chaotic environment. If the product boundary is clear, solutions architecture or implementation may be cheaper. [Baseten](https://www.baseten.co/blog/forward-deployed-engineering/)

Jove Zhong, Cresta Head of FDE, 6 October 2026: team grew from 1 to 50+ in 12 months. FDEs sit in product engineering so they can open PRs. “Customers don't pay for a demo. They pay for the distance between the demo and production.” Trips last at most about five days, usually two to three. An FDE usually runs two to four projects. Never ship without evals. Interview for judgment, not coding. “Every deployment should start much further ahead of the previous one.” [Cresta](https://cresta.com/blog/building-a-world-class-fde-team)

Anjor Kanekar, 19 May 2026: two coherent forks. Path A: FDE as product scout; the role should eat itself as the platform matures. Path B: sell outcomes and keep the toolchain internal; risk of Accenture-with-better-margins if the internal loop decays. A Path A FDE and a Path B FDE are different jobs under one title. [The FDE Fork](https://anjor.xyz/writing/2026/05/19/the-fde-fork-platform-or-outcomes/) On 13 October 2026 he described each Palantir deployment as a startup with two founders: strategist as CEO, FDE as CTO. Many-to-many staffing produces “I discussed with him and he said he will get this done.” [Two founders](https://anjor.xyz/writing/2026/10/13/two-founders/)

Vasu Avadhanula, October 2026: “Forward-deployed engineers find the product. Product management decides what becomes it.” Four outcomes: productize, configure, keep as a priced service, or retire. Two questions before a custom build: who owns this in a year, and what would make it configuration instead of code? [Avadhanula](https://vavadhanula.com/writing/forward-deployed-engineering-is-discovery-not-product)

Bazyl Horsey, Arvist CTO, October 2026: founding-engineer account of warehouse computer-vision deployment. Standardize the plumbing (RTSP, HTTP, MQTT). Productize on the third build. Hand customers SDKs so partners can deploy without him. He reported that over 90% of incidents were site power, network, or hardware; they still owned uptime. [Horsey](https://bazylhorsey.github.io/writing/distracted-forward-deployed-officer/)

Shilpa Balaji, former Palantir FDE recruiting lead, via First Round: implementation or configuration is not FDE. The model requires room for creativity. Living onsite is core. If a founder is very opinionated about the future product, they probably want a PM or an engineer who can talk to customers, not an FDE fleet. [First Round](https://review.firstround.com/so-you-want-to-hire-a-forward-deployed-engineer/)

## What former FDEs wish they had learned

Get data access before promising a demo. Ask why before building the requested feature. Learn the customer’s vocabulary. Admit what you do not know. Write down what happened so the next engagement starts further along. Treat productization as a separate skill from field hacking. Constantin said she was humbled by how hard it is to see the whole picture of a customer organization. Verma wrote that he had to unlearn the idea that not knowing something was shameful. Menahem wrote that the instinct to start solving immediately is the habit that holds engineers back in FDE work.

## Research implication

Any later skills treatment has to include data-access politics, decomposition, a customer week that is half meetings, and pay literacy: Glassdoor, Levels.fyi, Indeed, Lightcast, Revelio, and posted ranges cannot be averaged into one “FDE salary.”
