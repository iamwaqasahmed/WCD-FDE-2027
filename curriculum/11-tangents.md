# Tangents and later specialization courses

The flagship is the trunk. Tangents are later courses for learners who need depth in one stack, sector, constraint, or seat. A tangent never replaces the core. A person who only knows agents is not yet an FDE. A person who only knows a sector and cannot ship is not yet an FDE.

The 2026 market splits along four axes: who employs the engineer, what they build, what constrains the deployment, and whether the seat is actually software engineering. Teach that classification in the core. Use the tangents for depth.

Each tangent below is a candidate standalone course. Duration is a design range, not a promise.

## How to choose a tangent

Route from the diagnostic and from the learner’s target employers.

- Weak on agents or evals after the core: T1 or T2. Those tangents add depth. They do not replace Phase 3.
- Targeting Databricks, Snowflake, or a data-platform FDE seat: T3
- Targeting a lab: T4
- Targeting Palantir or Foundry-like platforms: T5
- Targeting defense or public sector: T6
- Targeting a hospital or payer: T7
- Targeting a bank, insurer, or payments firm: T8
- Targeting a factory or energy site: T9
- Targeting voice or contact-centre work: T10
- Targeting a life-science or drug-development customer: T17
- Already inside an enterprise: T12. Buyer literacy itself is already in the core.
- Moving toward lead or Echo work: T13 or T14

## T1. Agents and agentic systems, depth

**Length:** 6 to 8 weeks.  
**For:** learners who completed the core agent modules and still need production depth.

Agents, MCP, and evals are core. Almost every 2026 AI FDE post treats them as the default stack. This tangent is not a second introduction. It covers multi-agent orchestration only when evals justify it, production eval operations, AgentOps, and coding-agent review at customer scale.

Include: harness design, skills, MCP server design, identity for agents, trajectory evals, failure clustering, AgentOps.  
Do not include: a framework catalogue as the syllabus.  
Market analogue: Hamza Farooq’s Maven bootcamp and IIT Hyderabad’s build phase. Those are agent courses with FDE branding. This tangent is the honest version of that depth, after the core.

## T2. Evaluation engineering

**Length:** 4 to 6 weeks.  
**For:** learners who will own quality on FDE teams. FDE Factory’s “Forward Deployed Eval Engineer” title is a market signal, not a settled occupation.

Include: golden sets, SME review UIs, judge calibration, trajectory grading, release gates, production-trace mining, customer-owned eval assets.  
Husain and Shankar are the method core.

## T3. Data platform and lakehouse FDE

**Length:** 6 to 8 weeks.  
**For:** Databricks, Snowflake, Google Data Cloud, and similar seats.

Include: SQL and Spark at production level, lakehouse foundations, de-identification, semantic layers, SQL agents, lineage, cost.  
Job posts in this cluster ask for Python, SQL, and evals. The tangent should look like those posts, not like a generic data-engineering bootcamp.

## T4. Frontier-lab deployment

**Length:** 6 weeks.  
**For:** learners targeting OpenAI, Anthropic, and similar lab or DeployCo seats.

Include: working at the model frontier, framing capability gaps for research, eval-driven feedback to product, Codex or Claude Code harnesses, skills and plugins, when not to fine-tune.  
OpenAI’s October 2026 essay is the primary reading: start with the outcome, make the team obsolete, go find the harder problem.

## T5. Ontology and operational platforms

**Length:** 6 weeks.  
**For:** Palantir Foundry/AIP and similar operational platforms.

Include: data integration, ontology as operational model, workflow apps, access control, AIP-style bootcamp discipline, field-to-platform feedback.  
Distinguish the human FDE from Palantir’s AI FDE product. Teach vendor platforms as specimens. Do not become a single-vendor academy unless that is a later commercial choice.

## T6. Defense, intelligence, and public sector

**Length:** 6 to 8 weeks.  
**For:** cleared or clearance-track engineers, and commercial engineers who will touch government customers.

Include: doctrine versus commercial metaphor, clearance and citizenship constraints, ATO/RMF literacy, IL5/IL6 literacy, DDIL and air gap, contractor status, travel, dual-use ethics, procurement nouns that are not the FDE title.

Teach four separations: uncleared staff cannot “just remote in”; a FedRAMP authorization is not a customer ATO for the FDE-built system; IL6 is a SECRET enclave with extra citizenship limits; a working demo can still be blocked from production. Dual-use ethics uses Palantir’s human-rights policy, EFF’s outcome test, and the 2026 OpenAI and Anthropic defense statements as texts. A policy PDF is not proof of outcomes.

High-level only. No exploit content. No classified interiors. No targeting detail.

## T7. Healthcare and provider FDE

**Length:** 4 to 6 weeks.  
**For:** hospital, payer, and health-system deployments. Keep this separate from life sciences.

Include: PHI, HIPAA, human verification, clinical workflow, FHIR/HL7 literacy, Epic/Cerner/Athena-class integration, evidence grading of clinical outcome claims.

## T8. Financial services

**Length:** 4 to 6 weeks.  
**For:** banking, insurance, payments, and regulated review workflows.

Include: maker-checker, audit trails, PCI, model-risk conversations, reconciliation, why compliance can be a design input rather than a late veto.

## T9. Manufacturing and industrial

**Length:** 4 to 6 weeks.  
**For:** factory, energy, and supply-chain deployments.

Include: MES/ERP literacy, work orders, quality issues, OT/IT boundary, on-prem and air-gap commercial constraints, operator shadowing.

## T10. Voice and realtime agents

**Length:** 4 weeks.  
**For:** contact-centre and field-voice deployments.

Include: latency budgets, telephony basics, conversation evals, handoff to humans, multilingual constraints. OpenAI’s Presence story is a productization specimen, not a lab script.

## T11. Developer-tools and coding-agent FDE

**Length:** 4 to 6 weeks.  
**For:** Cursor, Cognition, GitHub Copilot, and similar seats.

Include: customer repositories, permission modes, review, migration programs, measuring engineering change, exit test that the customer keeps using the tool. Cursor’s public FDE talks emphasise configurability and the working team that remains. Assign the Cursor, Cognition, Decagon, and Factory talks as comparative cases. They do not share one FDE definition. Vendor outcome percentages stay labeled as claims until the measurement method is shown.

## T12. Internal and buyer-side FDE

**Length:** 4 to 6 weeks.  
**For:** enterprise employees who will absorb vendor work and keep systems alive after exit.

Include: Gartner’s three-phase buyer model, contract questions, internal embedding, vendor dependency, capability transfer as a deliverable. Anthropic Frontier Academy is aimed at this population. The tangent should teach the buyer’s job, not only the vendor’s. Cuofano, Clark, and Vijayaragavan are buyer and operating-model readings. Assign them only after the TOC or chapter list has been retrieved. Clark’s 50-chapter TOC was not retrieved on this pass.

Separate three buyer situations: vendor or lab FDE, partner-delivered FDE, and internal FDE. Internal FDE can recreate the same failure mode inside the firm: permanent glue, no handover, shadow IT. Read a live internal posting for handover, reuse, and anti-glue language. Red-team a live SOW for IP, knowledge transfer, exit, devices, residency, named staff, and a capability metric. If scope is already clear, a services model may be cheaper.

## T13. Deployment strategist and forward-deployed product

**Length:** 4 weeks.  
**For:** Echo-like seats, forward-deployed PMs, and FDEs who must do both jobs.

Include: problem framing, lighthouse customer selection, executive narrative, adoption, commercial sequencing. Programming is useful and not the centre. Palantir’s Deployment Strategist is the reference seat.

## T14. Leading an FDE practice

**Length:** 4 weeks.  
**For:** leads, not first-time FDEs. Rutgers EMBA’s “leading teams of FDEs” is the managerial cousin.

Include: when not to build an FDE function, staffing, quality bars, productization mechanisms, utilization versus learning, the consulting trap, career ladders.

## T15. Consultancy and SI delivery

**Length:** 4 weeks.  
**For:** people joining Accenture, Deloitte, and similar titled practices.

Include: billable delivery, partner co-delivery, how to keep outcome ownership and handover inside a services model, how to detect FDE-washing from the inside. Do not pretend an SI seat is a Palantir Delta.

## T16. Air-gapped, edge, and infrastructure FDE

**Length:** 4 to 6 weeks.  
**For:** defense-adjacent, semiconductor, private-inference, and disconnected industrial work.

Include: offline packaging, no-admin machines, edge and private inference constraints, transfer procedures, observability without vendor cloud. KleenPulse treats air-gap and edge as specialist lessons. They belong here, with a short literacy module in the core.

## T17. Life sciences FDE

**Length:** 4 to 6 weeks.  
**For:** drug-development, scientific operations, and inspection-ready deployments. Anthropic and OpenAI staff this as a named vertical.

Include: scientific workflow literacy, GxP and audit trails, evals of scientific work, partner-delivered architecture. Domain fluency is often the hiring gate. A bench-science degree is not a substitute for the core engineering craft.

## T18. Cybersecurity deployment FDE

**Length:** 4 to 6 weeks.  
**For:** security-product and detection-and-response deployments. DeployCo staffs this as a named track.

Include: secure embedding, detection and response workflows, human oversight, access control, customer security review. Defensive only. No exploit procedures.

## T19. China and APAC operating course

**Length:** 3 to 4 weeks.  
**For:** learners who will work those markets after the core.

Include: local clouds, SI partnership, language and title culture, 驻场, 客先常駐, and K-FDE rebrands. Teach CSIA 5D, Zhejiang six domains, AIIA organizational maturity, and vendor credentials as maps, not licences. Cover Japan Association versus FDE検定 as different objects. Cover Fastcampus Track A versus Track B, Saudi PDPL and NCA, and Singapore AIAP scoping. Do not collapse unlike grade scales. Full maps: [`14-regional-competency-maps.md`](14-regional-competency-maps.md). This is a regional operating course. It is not a different engineering craft.

## Tangents that should not be built

- A “prompt engineering FDE” course
- A multiple-choice CFDE clone
- A domain course that never ships software, sold as software FDE. Harvey’s legal engineers are a real adjacent seat. They are not the flagship graduate.
- “Forward Deployed Eval Engineer” as a separate profession. Evaluation is a core skill and a depth tangent, not a new occupation.
- China or APAC as a craft of its own. Local title inflation and outsourcing rebrands are real. The engagement craft is not regional.
- An EMBA certificate in “leading FDEs” sold as if it made the graduate an FDE.
- A course that freezes one 2026 agent framework as the profession

## Sequencing recommendation

Build the flagship first. Buyer-side literacy, agents, MCP, and evals stay in the core.

First tangent wave, ranked by how different the stack, law, or operating model is:

1. T3 Data platform / lakehouse
2. T6 Defense and public sector, only with instructors who know the constraint record
3. T5 Palantir / ontology platforms
4. T7 Healthcare
5. T8 Financial services
6. T17 Life sciences

Second wave:

7. T16 Air-gap and private inference
8. T15 Consultancy / SI
9. T12 Internal / buyer-side
10. T10 Voice
11. T11 Coding-agent / developer tools
12. T18 Cybersecurity deployment
13. T9 Manufacturing
14. T1 and T2 as depth courses for graduates who need more agent or eval practice
15. T4 Lab practicum
16. T13, T14, and T19 as adjacent or regional tracks

Do not launch a tangent catalogue before the flagship has produced defended graduates.

## Sources

Market analogues: [`18-references.md`](18-references.md) U3, U11, U16, U26. Husain and Shankar: R30, R31. Tangent lengths are design ranges.
