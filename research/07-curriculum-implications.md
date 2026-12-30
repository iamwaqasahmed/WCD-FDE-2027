# Curriculum implications

This file turns the research into a planning brief. It is a synthesis, not a claim that any employer has published this syllabus.

## What already exists in 2026

Formal university degrees titled “Forward Deployed Engineering” were not found as a mature academic field. What exists instead:

### Employer and investor programs

- **Palantir internships and new-grad FDSE tracks**, including commercial, U.S. government, and Warp Speed. Source: [Palantir Lever](https://jobs.lever.co/palantir).
- **Palantir AIP bootcamps** for customers, not for hireable FDEs. Useful as a pedagogy of “zero to use case in five days.” [palantir.com/platforms/aip/bootcamp](https://www.palantir.com/platforms/aip/bootcamp/)
- **Palantir Project Frontline**, described by Vinoo Ganesh as a rotation that turned about 250 software engineers into FDEs. Not a public course.
- **a16z FDE Fellowship**, 8 weeks, cohort 2 starting mid-January 2027, applications due 31 December 2026. Peer community for practicing FDEs and Applied AI leaders, not a beginner bootcamp. [build.a16z.com/fellowships/fde](https://build.a16z.com/fellowships/fde/)
- **Claude Frontier Academy / Frontier Deployed Engineer Residency**: nomination-only; 4-day intensive plus 12-week residency at the engineer’s own organization; target 10,000 engineers by end of 2027. First cohorts from Accenture, Bain, Capgemini, Deloitte, McKinsey, Morgan Stanley, Commonwealth Bank of Australia, Novo Nordisk. [Anthropic](https://www.anthropic.com/news/claude-frontier-academy)
- **DXC / Anthropic partner training**, described as training large numbers of Claude-certified FDEs. Verify current partner pages before citing headcount.

### Public learning paths adjacent to FDE

- [roadmap.sh AI Engineer](https://roadmap.sh/ai-engineer) — LLM, RAG, agents, eval, deployment. The New Stack recommends it as the technical half of FDE prep.
- Hamel Husain and Shreya Shankar evals materials and Maven course.
- UK GDS interview guidance.
- Books repeatedly recommended for the customer half: *The Mom Test*, *Interviewing Users*, *Inspired*, *The Product-Minded Engineer*. Palantir’s historical new-hire list, per Qureshi: *Impro*, *The Looming Tower*, *Interviewing Users*, *Getting Things Done*, *Principles*.

### 2026 FDE-branded courses and guides

These appeared as the title went mainstream. Quality varies. Use them as market evidence and as competitor scans, not as canonical sources.

- [Forge FDE 12-week curriculum](https://forgefde.com/curriculum)
- [Edversity FDE Program](https://fde-program.edversity.ai/lessons/welcome/curriculum)
- [Kleenpulse free FDE course](https://kleenpulse.github.io/forward-deployed-engineering/index.html)
- [FDE Field Guide](https://fdelab.dev/learn/)
- [Asresh/fde-curriculum on GitHub](https://github.com/Asresh/fde-curriculum)
- [FDE Academy books list](https://open-fde.ai/resources/books/)
- [FDE Lab resource library](https://fdelab.dev/research/resource-library.md)

The common pattern in these courses: software foundation, discovery, data/API connection, an evaluable AI workflow, deployment and monitoring, handover, and a portfolio case study. That pattern matches employer posts. What most short courses underweight is organizational politics, security review, production operations, and the productization loop.

Institute-backed certificates, U.S. university experiments, bootcamps, fellowships, certifications, and pedagogy sources are catalogued in [13-education-training-and-curricula.md](13-education-training-and-curricula.md). The short version: IIT Delhi, IIIT-Bangalore, IIT Hyderabad, IIT Kharagpur, and IIT Roorkee now run named FDE certificates; Northeastern, Berkeley, Northwestern, and Rutgers have smaller U.S. experiments; there is still no widely recognized undergraduate FDE major and no employer-standard FDE certification.

## Who the curriculum is for

Design at least three tracks. Employer bars differ.

| Track | Typical entrant | Hiring reality |
| --- | --- | --- |
| New-grad / early career | CS or engineering graduate | Palantir and some scaleups hire here; labs usually do not |
| Experienced SWE / data / ML | 3–8 years, little customer ownership | Main lab and hyperscaler pool |
| Solutions / consulting / founder | Customer-facing technical work | Strong fit if they can still ship production code |
| Internal enterprise engineer | Works at the buyer, not the vendor | Growing “internal FDE” demand |

## Learning outcomes

A graduate should be able to:

1. Enter an unfamiliar organization and map a real workflow, including exceptions and informal rules.
2. Negotiate data access and work inside identity, security, and compliance constraints.
3. Choose among process change, deterministic automation, and an AI system, and defend the choice.
4. Ship a production slice on the customer’s stack, not only a notebook demo.
5. Define evals and business metrics before claiming success.
6. Operate, monitor, and debug the system after launch.
7. Write a handover so the customer can run it.
8. Extract a reusable pattern and explain it to a product team.
9. Brief executives in business language without hiding technical risk.
10. Recognize FDE-washing, dependency risk, and ethically contested deployments.

## Proposed module map

### Module 1 — The field and the job
History, Delta/Echo/Dev, title variants, employer models, labor market, critiques. Seminar readings: Palantir Dev vs Delta, Qureshi, McGrew, Mabrey, Gartner, WSJ.

### Module 2 — Software craft for unfamiliar systems
Reading foreign code, debugging, APIs, testing, Git, CI, cloud basics. Palantir’s “working inside existing systems” competency belongs here.

### Module 3 — Data integration
Access, formats, pipelines, quality, permissions, audit. Constantin and Qureshi. Factory, hospital, and finance case studies.

### Module 4 — Discovery and scoping
Interviewing, shadowing, Mom Test, stakeholder maps, non-goals, saying no. Ramp’s scoping principle. Consulting case practice without becoming a slide-only consultant.

### Module 5 — Applied AI systems
RAG, agents, tools, MCP, model selection, cost/latency, safety. Use roadmap.sh as a map, then force production constraints.

### Module 6 — Evaluation and operations
Error analysis, golden sets, traces, regression gates, human review, on-call, incident communication. Hamel/Shreya. OpenAI’s validation-before-delivery habit.

### Module 7 — Security, governance, and regulated environments
Identity, data residency, PHI/PCI, audit artifacts, launch criteria. Use OpenAI financial-services and Google Data Cloud posts as specimens.

### Module 8 — Delivery, adoption, and change
Training users, workflow redesign, executive readouts, adoption metrics. McKinsey’s point that the job includes changing how work is done.

### Module 9 — Productization and the feedback loop
Gravel road vs paved highway. When to generalize. Field notes. Avoiding the octopus. Gartner’s finding that most engagements do not change the core product.

### Module 10 — Handover, ethics, and professional practice
Exit plans, knowledge transfer, travel and sustainability, customer selection, dual-use, writing. Gartner three-phase model. AWS self-sufficiency language.

### Capstone
A real or realistic customer engagement: discovery, brief, build, eval, deploy, handover, and a productization memo. Assessment should include a live customer or operator review, not only a code grade. Anthropic’s residency model — simulated deployment, then a real project, then a practical exam — is a useful external benchmark.

## Pedagogy

FDE skill is situated. Lectures are not enough.

- **Studio / clinic:** students take a messy workflow from a partner organization or a well-specified simulation with real constraints.
- **Apprenticeship:** pair juniors with seniors, as Ramp pods and Palantir field teams do.
- **Rotation:** Palantir’s Frontline idea — product engineers spend time in the field; FDEs spend time on the platform.
- **Case method plus build:** consulting cases train decomposition; they must be followed by working software.
- **Writing:** field notes, decision records, executive memos. Multiple sources say writing matters more as code gets cheaper.
- **Interview gym:** decomposition, foreign-code debugging, customer role-play, eval design.

## Assessment

Grade outcomes and judgment, not tool familiarity.

- Discovery quality: did they find the real problem?
- Scoping: did they cut non-goals?
- Production quality: auth, tests, evals, observability
- Adoption: can a user complete the workflow?
- Handover: can someone else run it?
- Generalization: what should become a pattern?
- Professionalism: writing, stakeholder handling, ethics

## What hiring managers say new people lack

From posts and practitioner interviews:

- Customer discovery that produces evidence rather than feature requests
- Production AI, especially evals and failure handling
- Comfort in someone else’s codebase and politics
- Business judgment and executive communication
- Ownership after the demo
- Domain learning speed

Dice’s Paul Farnsworth, quoted by Fortune: the differentiator is connecting technical knowledge to a business problem and producing a measurable result.

## Refresh cycle

This field moved faster in 2026 than most syllabi. Re-check quarterly:

- Live job posts at Palantir, OpenAI, Anthropic, Google, AWS, Databricks, Snowflake
- Whether “FDE” still means production code at the target employers
- Tooling: agents, MCP, eval stacks
- Labor-market numbers
- New critiques and buyer-side failure data

## Suggested reading sequence for instructors

1. Palantir, Dev versus Delta
2. Shyam Sankar, The Primacy of Winning; Science, 2009, for independent title use
3. Nabeel Qureshi, Reflections on Palantir
4. Bob McGrew, YC FDE playbook
5. Ted Mabrey, Sorry, that isn't an FDE
6. Leo Mehr, Ramp FDE essay
7. Colin Jarvis, What FDE means at OpenAI
8. a16z, Trading Margin for Moat, and Forward-deployed Job Titles
9. Foundation Capital, Services-as-Software
10. Gartner, September 2026 prediction
11. WSJ, Hottest Job in Tech Isn’t Very Glamorous
12. Sarah Constantin, Great Data Integration Schlep
13. Hamel Husain, Your AI Product Needs Evals
14. Anthropic, Claude Frontier Academy
15. Live job posts from at least five employers
16. First Round, “Do you really need a forward deployed engineer?”
17. a16z, “The Palantirization of everything”
18. Kevin Bai, AI Engineer, “Forward Deployed Engineering 101”
19. LinkedIn Economic Graph notes on FDE demand and representation
20. Palantir S-1 language on FDEs in Afghanistan and the industrial Midwest
21. Invest Like the Best / Shyam Sankar, “Celebrating Heretics”
22. No Priors / Shyam Sankar, 2023
23. AI Engineer / Natalie Meurer, “The Dirty Secret of Forward Deployed Engineering”
24. Palantir Q2 2026 earnings remarks on FDEs vs “sparkling sales engineers”
25. Media catalog in [10-media-books-talks-and-academic.md](10-media-books-talks-and-academic.md)
