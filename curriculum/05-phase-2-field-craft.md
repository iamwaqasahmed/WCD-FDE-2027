# Phase 2. Field craft

**Weeks 7–12. About 75 to 90 hours.**

## Purpose

Teach the work that happens before a model is interesting: finding the real process, getting the data, living with identity and legacy systems, and writing a scope a customer can sign.

This is the phase most AI bootcamps skip. It is also the phase practitioners say consumes the calendar.

## Outcomes

- Map a current-state workflow, including exceptions and workarounds
- Inventory systems, data, tools, and owners
- Negotiate a realistic access plan, including synthetic data while production access clears
- Load disagreeing exports without losing rows or money
- Write a scoped brief with non-goals, baseline, and acceptance bar
- Decide that a use case is not ready, or should not be built

## Week 7. Discover the work

Topics:

- Qualify the engagement first. OpenAI’s public bar: a clear objective, domain experts, system access, and a way to measure progress. If existing capabilities already solve the problem, an FDE is typically not needed. McGrew’s rule: if every customer can be treated the same, do not use this motion.
- Ask who the working team will be. A deployment with no customer counterpart is staff augmentation. Cursor’s public line: building alone in a cubicle is a problem.
- Fit diagnostic before the build: Cursor’s maturity-by-customization matrix, First Round’s company-fit test, OpenAI’s four engagement conditions.
- Two processes: the written SOP and the work people actually do
- Shadowing. Watching beats asking. Collect the customer’s nouns and verbs.
- Interview method: past behavior, not compliments. The Mom Test. Story questions: “tell me about the last time.” UK GDS observation: write what you saw, then interpret.
- Sales calls and support tickets are not discovery interviews.
- Exception archaeology
- Baseline metrics: volume, cycle time, error rate, quality measure
- Anthropic’s discovery method: deep dives, one business owner who can settle disputes, recordings, an Agent Requirement Document started on day one
- Vaughan’s split is useful: discover the work, discover what people know, discover the systems
- Anti-patterns: pitching in the first conversation; asking “would you use this?”; interviewing only the sponsor; taking the request as the problem; conference-room requirements

Studio: observe a messy workflow recording or a live volunteer process. Produce a current-state map and a list of exceptions.

## Week 8. Discover the knowledge and the politics

Topics:

- Tacit knowledge. Why interviews fail
- Four kinds of knowledge: written, spoken, habitual, forbidden
- Data owners as gatekeepers
- Access as a security and political negotiation
- AWS’s public sequencing: synthetic data can start the build while higher-privilege access clears
- Named identity, least privilege, and why a shared vendor login is unacceptable

Studio: a data-owner role-play. The DBA, legal, or security owner says no. The learner writes the access request, proposes a snapshot or masked alternative, replans the eval set, and still does not promise standing admin access.

Also due this week: a week-one infrastructure request list. Anthropic’s field notes say 14 of 15 recent deployments started without the needed infrastructure. The list names systems, APIs, credentials, network path, test environment, SME time, and the security-review path.

## Week 9. Enterprise data

Topics:

- Hostile CSVs, PDFs, scans, spreadsheets
- ETL kept separate; skip-and-report; idempotent upserts
- SQL forensics on undocumented tables
- Reconciliation when two systems disagree
- Data contracts, lineage, quality checks
- Documents at scale, honestly

Lab: load two exports that disagree, reconcile them, and produce a short data-readiness note. KleenPulse’s free course treats this as core. So does the flagship.

## Week 10. Systems, identity, and integration design

Topics:

- Inventory from the desk outward
- Systems of record versus systems of convenience
- ERP, CRM, ticketing, document stores as integration surfaces
- SOAP, XML, and other legacy contracts the customer still runs
- SSO, SCIM, roles, row-level security
- The interface ladder: UI, export, API, database, file drop
- When IT will not allow the sync pattern you prefer

Lab: an integration design for a customer estate with one undocumented system and one permission constraint. Include the audit trail.

## Week 11. Qualify, scope, and write the brief

Topics:

- Is the use case ready? Systems, process knowledge, data access, people, security path. Anthropic’s readiness checkpoint
- Agent-shaped or not. Rule out deterministic code, classical ML, and an existing product first
- Always be scoping. Ramp’s tension with “generalize the work” is the taste of the role.
- One-page brief and SOW: problem, user, baseline, slice, non-goals, decision rights, access, success test, exit criteria, owner
- RAID log: risks, assumptions, issues, dependencies. Codebasics treats this as core scoping craft. So does the flagship.
- Glean’s public line: define the problem and the success metrics, not the build. If capacity is full, ask what to drop.
- Saying-no drills: is this FDE work; is the requester the workflow owner; is the urgency real; is there a workaround; would other customers benefit; is there a named working team; where must a human remain; what is the exit; if we add this, what do we drop; if we are the wrong tool, say so
- Productization Decision Record: configuration, customer-specific, or reusable. Bhatnagar’s FDE-RE Layer is a practitioner framework, not a validated standard. Use the artifacts anyway.
- Value hypothesis and cost of being wrong

Studio: turn a deliberately vague enterprise ask into a one-page brief and a SOW. IIIT Bangalore scores this on the questions asked. The flagship does the same, and adds a written “no” or “not yet” option. A learner who immediately opens API docs fails the scoping oral.

## Week 12. Field-craft mini-capstone

The learner receives a customer pack: stakeholder quotes, a messy extract, a partial system inventory, and a security constraint.

Deliverables:

- Workflow and stakeholder maps
- Evidence ledger: observation, assumption, claim
- Data-readiness and access plan
- Scoped brief with non-goals, decision rights, and exit criteria
- Productization Decision Record
- A thin technical spike that proves one integration path
- A decision record: proceed, delay, or refuse

## Artifacts

- Qualification memo
- Week-one infrastructure request list
- Workflow map
- Knowledge and data-owner notes
- Reconciled dataset and data-readiness note
- Integration and identity design
- Brief and SOW
- Field-craft capstone pack

## Assessment

- Discovery quality: operators heard, exceptions captured, baseline named
- Data work: no silent drops, reconciliation explained
- Scope: non-goals present, acceptance bar testable, AI not assumed
- Professionalism in the data-owner and sponsor conversations

## Assigned reading

- Constantin, data-access politics
- Qureshi, integration and onsite learning
- Ganesh, nouns and verbs
- Som Nath, Monday discovery and four-way triage
- Ramp AI Engineer talk, for the Friday-night SAP scoping drill
- Anthropic Notes from the Field, agent playbook, discovery and readiness sections
- Anthropic infrastructure note, for the week-one request list
- Mabrey, Sorry, that isn’t an FDE
- IBM Coursera discovery course, used as a requirements specimen, not as the whole method
- Vaughan, discovery of work, knowledge, and systems
- 邴越, chapters 4–6, field diagnosis and delivery gates. Grade any sales claim on the author site
- Eric W, discovery through scope chapters, as a lab specimen. Do not copy the fictional customer into the studio packs

## Sources

[`18-references.md`](18-references.md) R1, R2, R3, R14, R16, R12, R13, R38, U9, B1, B5, B6, B10, B11, P10.
