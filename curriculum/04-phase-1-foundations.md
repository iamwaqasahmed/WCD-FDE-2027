# Phase 1. Foundations

**Weeks 2–6. About 60 to 75 hours.**

## Purpose

Build the production and professional floor. A learner who cannot ship a small service, read a customer’s week, or write a clear brief is not ready for field craft.

## Outcomes

- Ship a containerised service with tests, logs, auth, and a README a stranger can run
- Consume a third-party API under rate limits and partial failure
- Explain the FDE week without glamour
- Run a first discovery conversation and write back what was agreed
- Grade a public FDE case study for evidence quality

## Week 2. The role in practice

Topics:

- A real week: discovery, broken integration, demo, scope conversation
- Builder versus adoption work
- Travel, onsite, and remote embedding. Physical presence is common, not universal
- Accountability. Natalie Meurer’s public line is useful: accountability is the constant
- Grade a number before teaching it: forecast, preliminary study, posting index, vendor metric
- Labor snapshot: travel ceilings on vendor posts; no published burnout rate; pay series that do not measure the same thing
- International title literacy, short: Canada engineer-title rules; Singapore 2027 shortage-occupation listing; Japan, China, and Korea onsite-rebrand critiques
- Assigned: Palantir day-in-the-life; Qureshi, Reflections on Palantir; Constantin, The Great Data Integration Schlep; Mabrey, Sorry, that isn’t an FDE; Orosz, as market reality; Gartner 29 September 2026 prediction, labeled as forecast

Exercise: reconstruct one public deployment as a sequence of access, workflow, build, adoption, and leftover dependency. Mark what the source does not prove. Read three live postings. For each, record production-code requirement, post-go-live owner, product-loop language, quota or billable language, travel, clearance, pay type, year bar, and title-law risk. Classify the seat.

## Week 3. Production Python and service habits

Topics:

- Readable production code, types, errors, retries, timeouts, circuit breaking
- FastAPI or equivalent, Pydantic contracts, structured logging
- Tests that fail for the right reason
- Git, review, and working in a repo you did not create
- Secrets and config in an environment you do not own

Lab: take an inherited messy service and make it shippable. Do not rewrite it. Palantir’s public advice is the right instinct: engineers spend more time debugging code they did not write. IIIT Bangalore’s production-foundations course is the right difficulty. Bridge learners stay on this lab longer.

Exit gate for this phase: a working application plus a recorded walkthrough of a bug in code the learner did not write.

## Week 4. Enterprise APIs and sync

Topics:

- API keys, OAuth2, SSO/OIDC as they actually appear
- Pagination, rate limits, backoff, idempotency
- Webhooks, signatures, duplicate delivery, dead letters
- Reading vendor docs fast
- LearnFDE’s foundations bundle is a useful free analogue. The flagship keeps the integration core and drops any claim that this alone is FDE

Lab: a vendor-API integration that survives 429s, verifies webhook signatures, and can be re-run safely.

## Week 5. First customer conversation

Topics:

- Past behaviour, not compliments. The Mom Test
- Operators versus sponsors. McGrew’s warning about building what a CIO asked for
- Stakeholders: buyer, technical contact, user, blocker
- Writing the conversation back
- The 90-second explain

Studio: a recorded discovery call on a vague brief. The customer cannot write a spec. The learner must not jump to a chatbot.

## Week 6. Evidence and the first mini-capstone

Topics:

- How to grade a case study: independent evaluation, customer claim, joint PR, marketing, contract existence
- Separate five kinds of evidence: demo anecdote, offline eval, shadow-mode grade, production metric, causal claim
- Require the denominator, the window, and the judge. Deflection is not resolution until the metric definition is written down
- Identified versus realized savings
- The MIT 95% claim: preliminary methods, disputed paraphrase. Teach the deployment gap. Do not teach 95% as a settled failure rate
- NHS Federated Data Platform grading pack: NHS England case studies, OSR, Health Foundation, Foxglove, NAO, NDG, contract explainer. Assign each claim a grade. Separate causality, uptake, cost, lock-in, and access. The live NHS England case-studies page says the views and data have not been verified or quality assured by NHS England.
- Mini-capstone brief

Mini-capstone: ship a small working tool for a fictional operations team, containerised and documented, plus a one-page brief and a five-minute demo. IIT Delhi’s week-4 mini-capstone is the right shape. Add a critique of one public outcome claim. The NHS pack is the preferred specimen.

## Artifacts

- Shippable service
- API/webhook lab
- Discovery notes and written recap
- Case-study grade, preferably the NHS FDP pack
- Posting read: three seats classified with the three filters, plus travel, clearance, pay type, year bar, and title-law risk
- Mini-capstone repo and demo

## Assessment

- Lab quality: correctness, failure handling, logs, README
- Discovery: questions asked, facts separated from assumptions, no premature solution
- Mini-capstone: works, documented, demoed, and honestly scoped
- Evidence: MIT 95% labeled as a misquoted preliminary estimate; NHS claims graded without treating before/after as cause

## Assigned reading

- Mabrey, Sorry, that isn’t an FDE
- Gartner, 29 September 2026 prediction, labeled as forecast
- MIT NANDA preliminary PDF, plus one later 95% paraphrase
- NHS FDP grading pack: NHS England case studies, OSR, Health Foundation, Foxglove, NAO
- FDE Council travel snapshot, labeled as postings, not hours worked
- Levels.fyi FDE page, with the dated headline and the FAQ inconsistency taught together

## Tangent hook

Learners who fail the production diagnostic start the bridge track here. Learners who already ship production services may test out of Week 3 labs and spend the time on a foreign-repo debug.

## Sources

[`18-references.md`](18-references.md) R1–R3, R27, R32, R39, R40, D8, E1–E14, L3, L4, B10, C14, C15. Palantir’s existing-systems hiring page is R40.
