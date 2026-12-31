# Flagship architecture

## Program shape

Sell three products. The flagship is the middle one.

| Product | Length | Honest claim |
| --- | --- | --- |
| Intensive | 6 weeks | Simulated engagement, interview-shaped work samples, a defended scoping and eval plan. Not job-ready FDE. |
| Flagship studio | 36 weeks part-time, or 24 weeks full-time | Two engagement cycles, inherited-system work, standardized-customer practicals, one supervised live or partner deployment, external defense. |
| Residency | 12 months, after the flagship | Second live cycle, maintenance, handover, productization, workplace assessment. |

The flagship is a **36-week professional program** for working engineers, about **12 to 15 hours a week**, roughly **450 to 540 hours**. A full-time cohort can compress the same sequence into 24 weeks. Pedagogy research for this design also considered a 6-month studio. Six months can work if the studio is dense. It is too short if the calendar is lectures plus one simulated client. Duration without studio density is theater.

Five-week intensives can teach the shape of an engagement. Six-month institute certificates can teach a production AI stack. Neither is long enough to practise discovery, access, evals, security review, adoption, handover, and a second engagement. Anthropic’s own residency model is a short intensive plus twelve weeks of real deployment. The flagship copies that pedagogy, not Anthropic’s product.

| Block | Weeks | Purpose |
| --- | --- | --- |
| Phase 0. Orientation and diagnostic | 1 | Route the learner. Set the standard. |
| Phase 1. Foundations | 5 | Role, production craft, first customer conversation |
| Phase 2. Field craft | 6 | Discovery, data, identity, integration, scoping |
| Phase 3. Production AI | 7 | Retrieval, agents, evals, cost, guardrails |
| Phase 4. Enterprise delivery | 6 | Deploy, secure, operate, adopt, hand over, distill |
| Phase 5. Studio | 7 | One full simulated or live engagement |
| Phase 6. Capstone and defense | 4 | Second engagement, live defense, career pack |

Do not compress the flagship into five or six weeks and still call it the flagship. A 6-week intensive can be a feeder.

Judgment, ethics, and buyer literacy run through the core rather than as a separate academy. Week 1 sets the product-loop and buyer-exit test. Week 2 grades numbers and postings. Week 6 grades the NHS FDP pack. Week 21 redlines AWS versus Infor. Week 23 writes the customer-selection memo. Defense depth and full buyer-side practice stay in T6 and T12.

## Learner paths

Every learner takes the same core. Routing happens at the diagnostic.

| Path | Who | Extra work |
| --- | --- | --- |
| Core | Working software engineers with production experience | None beyond the core |
| Bridge | Engineers who can code but have never shipped a service | Extra Phase 1 labs on APIs, tests, containers, SQL |
| Switcher | Solutions engineers, consultants, PMs who already talk to customers | Extra production-craft labs; they may test out of some communication drills |
| Builder-weak-on-agents | Strong engineers with little LLM production work | Compress Docker and CI refreshers. Spend the extra time on traces, evals, retrieval, agent identity, and coding-agent review. Agents tangent may run in parallel from Phase 3. |
| Agent-strong-weak-on-field | People who can build agents and cannot run a customer meeting | Extra discovery and stakeholder studios |
| Model-fluent, cannot ship | People who can prompt and demo a notebook RAG | Extra production software, SQL, identity, deploy, and on-call. Do not start them on multi-agent frameworks or fine-tuning. |

Tangents are electives after the diagnostic, not a substitute for the core. A learner who is weak on agents still completes the core agent modules. The tangent adds depth.

Honest market tracks, separate from the pedagogy paths above:

| Track | Who | What the 2026 market actually supports |
| --- | --- | --- |
| Foundations | New grads or career switchers who already pass the SWE diagnostic | Palantir FDSE new grad, C3.ai new grad, possibly early-career deployed-engineer seats |
| Builder conversion | Three-to-five-year SWEs or data engineers | AWS, Snowflake, Salesforce builder seats, Scale, Ramp, Hippocratic, Cohere application FDE |
| Senior / specialist | Five-to-eight-plus years with customer delivery | OpenAI, Anthropic, Google, SpaceXSI, Glean; public sector only if clearance-eligible |

Prerequisites, required as evidence rather than certificates: production coding in Python plus one of TypeScript, Java, or Go; data structures and unfamiliar-codebase work; SQL; HTTP and auth; Linux, Git, basic cloud; written English a customer engineer and a non-technical manager can both follow. If a candidate cannot pass a Palantir-style coding screen, they are a software-engineering candidate first.

## Pedagogy

The job is learned by doing engagements, not by watching lectures.

- **Studio.** Each phase ends in a build or a customer artifact. IIT Delhi’s five portfolio builds are the right instinct. The flagship adds access politics, evals, handover, and a live defense.
- **Medical-residency model.** Learn from practitioners, practise on cases, then practise under supervision. Anthropic uses this language for Frontier Academy ([`18-references.md`](18-references.md) U25). The flagship uses it as pedagogy. Miller’s ladder is the assessment map: knows, knows how, shows how, does ([`18-references.md`](18-references.md) P7).
- **Standardized-customer practicals.** Short OSCE-style stations: discovery, security review, executive demo, incident. Two assessors. Immediate feedback. These measure simulated competence. They do not replace a defended deployment. Source for the station format: Harden et al., 1975 ([`18-references.md`](18-references.md) P13).
- **Cognitive apprenticeship.** A practitioner models a discovery call or a debug. Learners do the next one with coaching. Scaffolds fade. Learners write the decision down. Source: Collins, Brown, and Newman ([`18-references.md`](18-references.md) P9).
- **Case method.** Incomplete information, competing stakeholders, and a decision. Useful for discovery. Not a substitute for shipping.
- **Live defense.** A panel that can fail the learner. Architecture, economics, security, adoption, and exit. Change a requirement mid-defense.
- **Critique.** Learners grade vendor case studies and job posts. They do not recite them.

Simulated customers must include contradiction. LearnFDE’s industry briefs hide requirements in stakeholder quotes and plant a conflict. That is the right design. A brief that can be solved by reading the first paragraph is not FDE training.

Every project is labeled: fictional, simulated with actors, internal customer, or external customer. Never present a learning project as client work. Codebasics already does this in its FAQ and then blurs it in marketing. The flagship should not.

Live customer work is preferred when a real organization can sponsor a scoped, low-risk engagement with data rules. Taylor University’s Software Studio is the published analogue: students build production-quality software that real external customers deploy and use, typically with nonprofits. The paper also says those projects are not “bet the business” work; they are often “nice to have” features ([`18-references.md`](18-references.md) P12). The flagship keeps that project-selection rule. The remaining live-customer safety rules are a design choice: a named owner; no SLA the school cannot keep; a senior reviewer before anything reaches the customer. If a live customer cannot be staffed honestly, run a partner-graded simulated deployment and say so.

Cohorts stay small enough to coach. Design choice: 16 to 24 learners. A 200-person batch cannot run standardized-customer stations or a studio. Operating detail: [`25-instructor-operating-guide.md`](25-instructor-operating-guide.md).

## Weekly rhythm

A typical week:

- One live studio or seminar, two to three hours
- One technical lab or field exercise
- Assigned reading from primary sources, not from SEO explainers
- Artifact due: a brief, a trace, an eval result, a stakeholder note, or a decision record

Office hours exist for debugging and for rehearsal of customer conversations. Rehearsal is part of the work. Vaughan’s handbook appendix lists the conversations that matter: the sponsor with a solution, the expert who skips the workaround, the data owner who will not engage, the security review, the late request, the reluctant receiving team.

## Staffing the program

A premium program needs three kinds of instructor:

1. A practising or recently practising FDE who can run a customer studio
2. A production engineer who can fail a weak system
3. A reviewer for security, evaluation, and evidence quality

Guest practitioners beat celebrity lectures. The research corpus already names the primary voices. Use them as readings and, where possible, as critics of student work.

## What the certificate means

Publish two tiers. **Defended** means the learner passed the gates, the studio, the capstone, the handover test, and the live defense. **Participated** means attendance without that standard. IIT Delhi’s 50 percent marks and 50 percent attendance bar is too low for a premium claim. Masai’s printed completion bar, 65 percent attendance and at least 30 percent overall score, is lower still. A program that cannot fail people will be treated as theater.

The certificate does not mean a government licence. No such licence exists. CSIA’s own draft says a capability certificate does not replace legally required occupational qualifications. Japan FDE Association prints 国家資格ではありません. China, Japan, AWS, Anthropic, Tencent, Huawei, Alibaba, and vendor councils sell different objects under similar names. Do not collapse unlike grade scales. The flagship should say that in the first week. Employers still screen shipped systems and judgment. Paluch’s 2026 scan found almost no FDE postings asking for a course or a frontier-lab certificate. Regional maps are in [`14-regional-competency-maps.md`](14-regional-competency-maps.md).

## Pricing implication

This file does not set a price. It does set the product. A flagship that costs more than O’Reilly’s five-week intensive or Maven’s six-week agent bootcamp has to include the studio, the defense, critique of evidence, and instructor time on customer rehearsal. If those are missing, the program is a content library.

## Relationship to later courses

The flagship is the trunk. Tangents are separate courses, sold later, for people who need depth in agents, data platforms, defense, a regulated sector, buyer-side FDE, or leadership. A learner may take a tangent during Phase 3 or after graduation. The flagship remains the course someone takes when they say they want to learn forward deployed engineering.

An optional residency can follow graduation: twelve months, with a mentor, including a second live or high-fidelity engagement and a second defense. That residency is how the program approaches Anthropic’s medical model. It is not required for the flagship certificate. A course can teach the craft. It cannot replace a company’s own role definition, mentors, and a product team that absorbs field work.

## Sources

[`18-references.md`](18-references.md) U1, U2, U12, U15, U25, P7, P9, P12, P13, C1, C10, L2. Duration, grade weights, and cohort size are design choices.
