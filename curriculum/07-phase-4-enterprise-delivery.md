# Phase 4. Enterprise delivery

**Weeks 20–25. About 75 to 90 hours.**

## Purpose

Take a working system through the part of the job that kills pilots: customer environment, security review, operations, adoption, handover, and the productization note.

## Outcomes

- Deploy into a constrained customer-like environment
- Pass a security and governance review
- Run shadow mode and a go/no-go on evidence
- Train operators and measure adoption, not only accuracy
- Hand over a system another engineer can run
- Write a field note that separates customer-specific work from a reusable pattern
- Present an executive readout tied to a baseline

## Week 20. Deploy into their world

Topics:

- The deployment spectrum: laptop, vendor cloud, customer VPC, on-prem, air gap
- Containers, CI into an environment you do not fully control
- SSO, secrets managers, egress, proxies
- Working without production admin rights
- Environment contract: what they run and what they allow
- The infrastructure that is usually missing at kickoff: backend access, frozen eval snapshots, a governed tool gateway, a runtime that matches evals and production, transcript storage with retention and SSO, an eval harness, and CI that promotes only versions that pass regression evals
- Transcript stores belong inside the customer network. Transcripts inherit whatever the agent read.
- AWS Ground / Orchestrate / Prove as a technical checklist, not as a product course

Lab: a deployment package a customer platform team could review: container, identity, secrets, rollback, smoke test.

## Week 21. Security, governance, and the review

Topics:

- Threat model for an embedded engineer and for an agent
- Trust boundaries, tenancy, audit logs
- Prompt injection, poisoned retrieval, tool misuse
- Excessive agency. Assume every granted permission will be used.
- The lethal combination: private data, untrusted content, and a path to send data out. Cut a leg, usually exfiltration.
- Agent identity separate from the user, the runtime, and the tool call
- Regulated architecture: decide what the agent may reason about, what it may do, and what must stay outside its authority. Databricks’ field line: the agent can investigate the control; it cannot become the control.
- Governance record: purpose, data, evals, owner, human review, retirement
- Sector overlays at literacy level: HIPAA, PCI, GDPR, DPDP, SOC 2. PHI needs a BAA before access. “The engineer is only helping” does not remove business-associate status
- Named identity, least privilege, topology, data class, device, logs, residency. High-level only
- Contract questions: who owns field-built code, prompts, evals, connectors, and runbooks; knowledge transfer as a deliverable; exit if the internal team is not ready; customer modification rights; residency of prompts, logs, and embeddings; whose device holds customer data; vendor-access audit logs; internal owner after week one; six-month independence
- AWS FDE Terms versus Infor FDE Terms as an IP contrast. AWS assigns Developed Content to the customer and lets it run without AWS Delivery Tools. Infor owns the work product and licenses it until the Order Form ends. Contract text, not daily practice
- U.S. copyright default as literacy: vendor employees usually create vendor-owned software unless the contract assigns it

Studio: a security-review role-play. The learner must answer as the counterpart to the customer’s security team. High-level defensive practice only. Also due: a one-page redline of a fictional FDE SOW against AWS versus Infor.

## Week 22. Shadow mode, Day-2 ownership, and the ship decision

Topics:

- Production setup and smoke test
- Shadow mode beside the current process
- Go/no-go on the acceptance bar agreed earlier
- Named owner, rollback trigger, on-call
- Sampled QA after go-live. SOP change forces an agent or eval change
- Drift, cost per case, incident writing
- Why demos lie

Lab: run the Phase 3 system in shadow against a held-out live-like stream. Write the ship decision with evidence. Then run a simulated Day-2 week: one incident, one cost or drift alert, one SOP change, and a sampled QA note. A deploy screenshot is not the lab.

## Week 23. Adoption and change

Topics:

- Go-live is not adoption. Increased usage is not automatically business value.
- Training by doing. Knowledge is not ability.
- Why people override, and why override must be allowed
- Champions, threatened experts, anxious managers, job-fear
- Workflow redesign. Shatzkamer’s line is the teaching point: an agent built from the process as written automates work nobody performs
- Freeze the new way of working as an SOP, including human takeover
- ADKAR as a diagnostic, not as a percentage to recite. Prosci’s published adoption figures are vendor claims.
- Executive writing: situation, complication, question, answer. Do not hide bad news.
- Zhejiang acceptance dimensions: effect, efficiency, use, compliance

Studio: an operator training session and an adoption plan. Measure use, not only model score. Include a live-but-unused case: the system is in production and operators still keep the spreadsheet.

Ethics drill, same week: the customer asks for covert employee scoring, or asks the readout to report deflection as resolution. Grade the refusal, the honest metric, and the residual harm to the people whose work is being automated.

Customer-selection memo: refuse a customer, a data use, or a workflow, and document why. Separate vendor policy, advocacy, and government or customer use. NHS access, Palantir’s human-rights policy, EFF’s outcome test, and the 2026 OpenAI and Anthropic defense statements are the reading pack. Company statements are not audits.

## Week 24. Handover and the autonomy ladder

Topics:

- Observer, co-builder, autonomous operator
- Runbooks, admin surfaces, eval ownership, SOP updates
- Documentation that survives
- The permanent-crutch anti-pattern. Gayle: a deployment that depends on you is a deployment that failed
- The six-month test: can they extend the system without you?
- Exit test: the customer team can run a normal day and an exception day, explain the eval baseline and rollback trigger, change a rule and re-evaluate, name the owner after week one, and show usage rather than only go-live
- Exportability: knowledge, configuration, eval sets, and run data must be able to leave with the customer
- Hypercare: the first weeks after handover, with a named owner and a rollback path. Salesforce’s partner delivery model names this. Most bootcamps stop at demo day.

Lab: a handover pack. A different learner must operate the system from the pack alone, including one exception path.

## Week 25. Distill, economics, and the executive readout

Topics:

- Always be scoping versus generalize
- Configuration, connector, or platform capability. Som Nath’s four-way triage.
- Friday fold-back. If Friday does not happen, the week was consulting.
- Field note: pattern, second-tenant test, what must not travel to the next customer
- Split generic parts from tenant-specific parts. CSIA Distill asks for that split before reuse
- Business-result acceptance: effect, efficiency, use, compliance. Go-live is not the test
- FDE brain: question, reference, lesson, playbook, then reusable skill. PostHog’s compounding ladder.
- Second-use-case test. Microsoft’s line: if the second use case costs as much as the first, the team built a project rather than a capability.
- Unit economics, cost to serve, identified versus realized value
- Executive readout: outcome, evidence, risk, ask
- Productization often fails. Teach the organizational conditions that make Distill possible

Mini-capstone: executive readout plus field note plus handover pack for the Phase 3 system, now deployed, shadowed, and handed to another learner.

## Artifacts

- Deployment package
- Security and governance note
- Shadow-mode report and ship decision
- Adoption plan and training record
- Handover pack and runbook
- Field note
- Executive readout

## Assessment

- Deploy: runs in the constrained environment; rollback works
- Security: least privilege, audit, honest residual risk
- Ship decision: evidence against the pre-agreed bar
- Handover: another learner can operate it
- Distill: reusable pattern named; customer secrets not leaked into the pattern
- Readout: business metric, baseline, and what did not work

## Assigned reading

- AWS FDE public method and FDE Terms
- Infor FDE Engagement Terms, as the IP contrast
- NHS England FDP FAQ, NDG access response, privacy notice, and contract explainer, for the customer-selection memo. No NHS England page titled “access statement” was found on 31 December 2026.
- Gartner, 29 September 2026 prediction, labeled as forecast
- Forrester buyer expectations, November 2026
- Anthropic playbook, shadow mode through sustain
- Anthropic infrastructure note: missing access at kickoff is the usual schedule risk
- PostHog, what FDE teams get wrong
- Som Nath, Friday fold-back
- Microsoft Frontier essay on process as written versus process as performed, and the second-use-case test
- AWS FDE pages, as a 2026 hyperscaler pattern. Separate operating claims from marketing
- a16z Palantirization essay, for the platform boundary
- Factory talk, for agent readiness and customer-owned traces
- Decagon talk, for custom work that must become self-serve
- KleenPulse handover lesson and Asresh chapters 18–19, as free specimens of handover and honest value readout. Write original labs. Do not paste a third-party course into a paid product
- Fan Bing afterword and Richard Xu parts 4–5, assigned as commercial and ethics literacy. Both texts restrict commercial reuse. Teach the ideas. Do not republish the chapters
- Ghanemzadeh, buyer note and cargo-cult chapter, with the 95% claim graded
- Cuofano, wedge and residue hierarchy, as buyer-side context

## Sources

[`18-references.md`](18-references.md) R7–R13, R16, R17, R22, R23, R36, R37, D8, D11, E4–E6, E14–E16, R43, U13, U14, B3, B4, B8, P1–P6. AWS and Infor IP terms are R9 and R10.
