# Primary readings

Snapshot: **31 December 2026**. These are the assigned practitioner and company texts. Trade books come after them. Quotes used in class must be checked against the live page. URLs are in [`18-references.md`](18-references.md) R1–R41 and D3–D5.

The through-line: FDE is a product strategy that uses embedded engineering to turn messy customer reality into a production outcome and a reusable capability. A reading that stops at “sit with the customer and write code” is incomplete.

## Reading order

1. Palantir, Dev versus Delta; day in the life of an FDSE; day in the life of a Deployment Strategist.
2. Nabeel Qureshi, Reflections on Palantir. Sarah Constantin, The Great Data Integration Schlep.
3. Ted Mabrey, Sorry, that isn’t an FDE. Bob McGrew, YC FDE playbook transcript. Shyam Sankar, The Primacy of Winning, plus the FDE section of the 29 October 2026 Stratechery interview.
4. Vinoo Ganesh, Latent Space FDE best practices. Som Nath, What “forward deployed” actually means. Ramp essay and Ramp AI Engineer talk.
5. First Round, So You Want to Hire a Forward Deployed Engineer. a16z, The Palantirization of everything, and Trading Margin for Moat. Gergely Orosz as market reality.
6. OpenAI, What FDE means at OpenAI, and the OpenAI FDE business page. AWS FDE announcement and product page, labeled as vendor method plus marketing.
7. Anthropic Notes from the Field: agent playbook and infrastructure note. Microsoft, Transformation capacity. Databricks, four AI architecture patterns for regulated industries.
8. PostHog, What most FDE teams get wrong. Anjor Kanekar, How do you grow FDEs?
9. Gartner, 29 September 2026 press release, labeled as forecast.
10. AI Engineer talks from Cursor, Cognition, Decagon, Factory, and Ramp, as company-specific variants. Vendor metrics stay labeled as claims.

## What each source is for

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

## Access flags

| Item | Status on 31 December 2026 |
| --- | --- |
| Palantir posts, Qureshi, Constantin, Mabrey, Ramp, OpenAI, AWS, Anthropic, PostHog, Som Nath, Anjor | Public |
| Latent Space Ganesh | Public in this fetch |
| YC McGrew transcript | Public |
| Sankar Primacy of Winning | Public |
| Stratechery interview | Retrieved in full on this pass. Often paywalled elsewhere. Assign the FDE section. |
| Pragmatic Engineer 2025 deep dive | Free as of November 2026. March and May 2026 Pulse pieces retrieved as free public versions. |
| First Round “Do you really need…” | Teaser. Assign “So You Want to Hire…” |
| Gartner | Press release public. Full research note not retrieved. Channel Dive figures on fees and headcount are secondary and were not in the press release. |
| AI Engineer talks | Primary transcripts or official talk pages retrieved. Secondary recaps are not the assignment. |

## Canonical sequence the readings support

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

## Artifacts these readings add to the graduate pack

- Fit diagnostic or no-go matrix
- Working-team roster
- One-page product thesis
- Authority-boundary diagram
- Expert-review page: case, agent answer, expected answer, transcript
- FDE brain entry: question, lesson, playbook
- Architecture defense, Anjor’s murder board

## Company talks do not share one definition

Cursor starts with a no-go matrix. Factory refuses services. Decagon equates FDE with product engineering. Cognition maps a coding agent onto the software lifecycle. Ramp automates scoping. Students compare the definitions. They do not memorize one.

## Sources

URLs: [`18-references.md`](18-references.md) D3–D5, R1–R41. Book tables of contents: B1–B9.
