# Buyer side, contracts, security, and internal FDE

Most FDE writing is vendor-side. Buyers experience a different problem: a working system they cannot change after the vendor leaves.

The FDE title now covers three buyer situations that should not be mixed:

1. **Vendor or lab FDE.** Palantir, OpenAI, Anthropic, AWS, Microsoft Frontier Company, Google Cloud. Engineers sit inside the customer and are supposed to feed the vendor product.
2. **Partner-delivered FDE.** Accenture, Deloitte, DXC, Cognizant, and similar SIs. Scale is the pitch. Gartner and Forrester warn the work can revert to consulting.
3. **Internal FDE.** The buyer’s own employee, embedding with internal business or engineering teams. This is the 2026 shift documented by WSJ, Forrester, and live job posts.

## Gartner’s three-phase buyer model

Gartner, 29 September 2026, is the clearest public buyer checklist. [Press release](https://www.gartner.com/en/newsroom/press-releases/2026-09-29-gartner-predicts-70-percent-of-enterprises-will-abandon-agentic-ai-built-by-vendor-forward-deployed-engineering-by-2028)

**Before signing.** Use FDE only for problems that need deep product expertise, rapid adaptation, or close integration. Name an executive sponsor accountable for business outcomes, not only the implementation budget. Contract deliverables, knowledge transfer, IP rights, and exit.

**During delivery.** Embed FDEs with internal domain experts, engineers, and end users. Validate business results and the operating model, including autonomy versus human oversight, exception handling, and governance.

**Exit.** Execute the exit plan. Success is the enterprise’s ability to manage, optimize, and scale the system.

Gartner’s forecast — 70% abandonment by 2028 — is a warning about dependency, not a measured failure rate. Mukul Saha: “FDE success starts with getting the engagement structure right, from scope and incentives to governance, ownership, and exit.” Gartner also says many providers now use “forward deployed” as a label for implementation, professional services, solution engineering, or AI consulting.

Forrester, 19 November 2026: “the titles don’t always tell buyers what expertise they’re getting.” Buyers should establish who owns business rules, prompts, evaluation criteria, and integrations; whether those assets can be reused outside the platform; define success in business terms; assign an internal owner; and make knowledge transfer part of the vendor’s responsibilities. [Forrester](https://www.forrester.com/blogs/fdes-are-everywhere-what-b2b-leaders-should-expect/)

## What AWS and Microsoft say buyers should keep

AWS: customers should leave with deployed systems, knowledge graphs, runbooks, architecture documentation, and trained internal champions. The semantic layer is deployed into the customer’s own AWS account. Customer data stays inside the customer’s governance framework. [AWS](https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers)

Microsoft: customer IQ — proprietary data, expertise, workflows, decision processes — must not be used to train models in ways that commoditize the customer. [Microsoft](https://blogs.microsoft.com/blog/2026/07/02/microsoft-frontier-company-ai-engineering-that-amplifies-and-protects-your-intelligence/)

These are vendor commitments. Buyers still need them in contracts.

## Contract questions a buyer should be able to answer

Public sources do not publish a standard FDE contract. The questions below are synthesized from Gartner, AWS, Microsoft, and practitioner accounts.

- Who owns field-built code, prompts, eval sets, connectors, and runbooks?
- What knowledge transfer is a deliverable, not a courtesy?
- What is the exit date, and what happens if internal teams are not ready?
- Can the customer modify the system without the vendor?
- Where does customer data reside, and who can access it?
- Are vendor engineers on customer laptops, jump hosts, or vendor machines?
- What audit logs exist for vendor access?
- Is the engagement priced as subscription, professional services, or outcome? ICONIQ found all three. [ICONIQ](https://www.iconiq.com/growth/reports/the-fde-advantage-turning-deployment-into-compounding-value)
- Who is the internal owner after week one, not only the executive sponsor?
- Can the internal team independently extend the system six months after handoff, without a change order? Gallacher treats that as the capability test. [CMR](https://cmr.berkeley.edu/2026/09/ai-reinvention-series-build-buy-or-rent/)

Palantir’s 2020 prospectus is the vendor-side IP warning. Palantir sells platforms “on a productized basis.” It notes that many customers expect labor contracts in which custom software IP is often owned by the customer. A productized FDE vendor may retain field-built IP unless the contract says otherwise. [424B4](https://www.sec.gov/Archives/edgar/data/1321655/000119312520258493/d904406d424b4.htm)

Public practitioner advice converges on the same clauses: name an internal owner before signing; put capability transfer in the SOW as its own deliverable with its own acceptance test; date the exit. Public vendor MSAs that implement those clauses were not found in this pass.

## Security and operational constraints

Embedding is a security event. Public job posts and practitioner essays recur on the same constraints:

- Least privilege, customer identity, and secrets handling
- VPC, private link, or on-prem deployment
- Airgap, DDIL, and no admin rights on government machines
- Healthcare PHI, finance PCI, GDPR/DPDP, data residency
- Semiconductor and defense customers who will not put factory or mission data on a public cloud. Constantin describes a prospective vendor being asked to spend more than $1 million on a secure room before the sale closed. [Constantin](https://sarahconstantin.substack.com/p/the-great-data-integration-schlep)
- Qureshi: Palantir’s answer to access fights was to build security controls into the integration layer — RBAC, row-level policies, markings, audit trails

Defense-specific clearance, DFARS, and contractor-accompanying-the-force rules are in [11-defense-government-and-dual-use.md](11-defense-government-and-dual-use.md). The sourced constraint record, including IAM, FedRAMP/IL5/IL6, HIPAA/PCI/GDPR/DPDP, devices, IP, and screening, is in [20-security-compliance-legal-operational-constraints.md](20-security-compliance-legal-operational-constraints.md).

## Internal FDE

The buyer-side counterpart is growing.

- Anthropic’s Frontier Academy trains customer and partner engineers to lead Claude deployments inside their own organizations. First cohorts included Accenture, Bain, Capgemini, Deloitte, McKinsey, Morgan Stanley, Commonwealth Bank of Australia, and Novo Nordisk. [Anthropic](https://www.anthropic.com/news/claude-frontier-academy)

Named 2026 internal or buyer-side seats, from live or recently indexed posts. Job posts expire. Closed posts are hiring evidence, not currently open roles.

| Employer | What the posting says | Source |
| --- | --- | --- |
| Great-West Lifeco | Building an FDE team of about 35; pods of 3–5; embed with a segment; leave systems others can run. Jobs.ca reproduction, 11 Dec 2026 | [Jobs.ca](https://www.jobs.ca/great-west-lifeco-inc/jobs/forward-deployed-engineer-waterloo-on-49e0b2f2e76c) |
| Citi | VP FDE, New York; embed with business and data teams; evals as CI/CD gates; feed field learning into reusable platform components. $142,320–$213,480. Anticipated close 21 Dec 2026; page still rendered 30 Dec | [Citi careers](https://jobs.citi.com/job/new-york/vice-president-forward-deployed-engineer/287/104609916992) |
| Goldman Sachs | Core Engineering Shared Services AI “operates as an internal forward-deployed AI engineering function”; knowledge transfer into long-term engineering ownership. Bengaluru VP | [Goldman Sachs](https://higher.gs.com/roles/185534) |
| Target | Embed with internal engineering and product teams; turn patterns into reusable components. $98,000–$176,000 | [Target careers](https://corporate.target.com/jobs/w54/28/sr-engineer-forward-deployed-engineer-fde-ai-platforms-team) |
| Novartis Data42 | Embedded delivery on Palantir Foundry. $160,300–$297,700 | [Novartis Workday](https://novartis.wd3.myworkdayjobs.com/en-US/Novartis_Careers/job/Forward-Deployed-Engineer--FDE--Data42_REQ-10079404) |
| Pfizer Sanford | Manager, Forward Deployed Engineering for site operations; Power BI, Power Automate, Copilot Studio. Closer to site digital / low-code FDE than Palantir-style platform FDE. $99,200–$165,400 | [Pfizer Workday](https://pfizer.wd1.myworkdayjobs.com/pfizercareers/job/united-states---north-carolina---sanford/manager--forward-deployed-engineering_4969616-2) |
| NVIDIA Operations | Internal FDE on Foundry/AIP for NVIDIA’s own supply chain. Santa Clara base $217,500–$416,000. Posting said applications accepted at least until 29 Nov 2026; body still readable 30 Dec | [NVIDIA](https://jobs.nvidia.com/careers/job/893398512598) |
| Apple | Internal Forward Deployed Software Engineer seats embedding with Apple engineering teams | [Apple 200693427](https://jobs.apple.com/en-us/details/200693427/forward-deployed-software-engineer-platforms-engineering-enterprise-technology-services) |
| Microsoft | Internal Principal FDE for Silicon, Cloud Hardware, and Infrastructure Engineering. Page said no longer accepting applications on 30 Dec 2026 | [Microsoft careers](https://apply.careers.microsoft.com/careers/job/1970393557131934) |
| BCBSRI | Internal FDE; knowledge transfer so internal teams can run the system; HIPAA. $116,900–$187,100 | [BCBSRI Workday](https://bcbsri.wd1.myworkdayjobs.com/en-US/BCBSRICareers/job/Forward-Deployed-Engineer_JR100534) |
| Prologis | First FDE hire; 9–12 month domain assignment “without creating permanent embedded support”; success includes scaling “without creating fragmented architecture, unmanaged technical debt or permanent custom-support obligations.” $200,000–$285,000. Apply-by date 17 Feb 2027 | [Prologis Workday](https://prologis.wd5.myworkdayjobs.com/en-US/Prologis_External_Careers/job/Lead-Forward-Deployed-Engineer_R6794-1) |

NVIDIA and Palantir announced on 10 September 2026 that the Foundry/AIP stack was “first being deployed within NVIDIA’s supply chain,” retaining “control and ownership of proprietary data.” Buyer reading: NVIDIA used a vendor platform, then hired internal Foundry FDEs to own the operating system of the supply chain. NVIDIA also hires external Senior FDEs for open models; those are vendor-side roles. [NVIDIA Newsroom](https://nvidianews.nvidia.com/news/nvidia-and-palantir-bring-sovereign-intelligence-to-critical-supply-chains)

JPMorgan Chase uses adjacent titles more than “FDE.” An Applied AI Deployment Strategist posting says the hire will embed with business teams and turn opportunities into production AI solutions, and prefers forward-deployed experience. Treat JPMorgan as mixed. [JPMC](https://jpmc.fa.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1001/job/210804087)

UnitedHealth / Optum’s December 2026 “Forward Deployed Engineer” posting is client-facing work sold to payers and providers, not an internal buyer FDE. [UnitedHealth careers](https://careers.unitedhealthgroup.com/en/job/united-states/forward-deployed-engineer-fde-remote/34088/96560793312)

TechCrunch, citing Christian & Timbers, reported enterprises hiring internal FDEs so proprietary processes stay in-house. Christian: “Everybody’s concerned that if they give up their proprietary business processes, [the AI firms] can compete with them.” C&T is an executive-search firm. Its 2,000 / 17,000 / 2,100% figures are firm research, not audited labor statistics. C&T’s 18 June 2026 essay: “When the engagement closes, that knowledge leaves.” The same essay repeats Indeed’s 643-to-5,330 April figures; those Indeed numbers were later treated as indexed values, not raw counts. [TechCrunch](https://techcrunch.com/2026/07/30/forward-deployed-engineers-are-the-ai-industrys-latest-talent-obsession/), [C&T](https://www.christianandtimbers.com/insights/why-enterprises-are-building-internal-fde-teams)

WSJ, 3 November 2026, named Target, Barclays, Bausch + Lomb, and American Express among companies advertising in-house FDE roles. The live WSJ page is paywalled after the opening. Barclays and American Express live employer pages were not confirmed on 30 December; cite WSJ for the hiring fact. [WSJ](https://www.wsj.com/cio-journal/demand-for-forward-deployed-engineers-is-leading-to-1-5-million-paychecks-c1cd713a)

EY US created Assurance FDEs inside audit engagement teams, with a stated path from client-specific work into the EY Canvas platform. [EY](https://www.ey.com/en_us/newsroom/2026/11/ey-us-introduces-assurance-forward-deployed-engineers)

Forrester’s Ashutosh Sharma called vendor FDEs “training wheels” that work only if someone eventually takes them off, and wrote that the real future of FDEs is on the buyer’s payroll. [Forrester](https://www.forrester.com/blogs/forward-deployed-engineers-are-the-training-wheels-for-ai-reinvention/)

Internal FDE is how a buyer absorbs a vendor engagement. Without an internal owner, Gartner’s exit phase fails.

FDE Council, 5 December 2026: 434 vendor/consultancy FDE-family postings versus 15 in-house postings in 90 days. Authors say do not read 434:15 as a market ratio; the in-house count is a floor. In-house roles skew senior. In the small full-text sample, 65% of consultant postings mention travel and 0 of 7 in-house postings do. [FDE Council](https://www.fdecouncil.com/research/in-house-vs-consultant-fde/)

Internal FDE can recreate the same failure mode inside the firm: permanent glue, no handover, shadow IT. Prologis’s posting is unusually explicit about avoiding that. Buyer-side work can also be enablement rather than engineering, which is a different job under the same title.

## Partner-delivered FDE

Accenture markets Reinvention Deployed Engineering and a Microsoft FDE practice. Deloitte publishes a 3 days / 3 weeks / 3 months cadence. DXC’s June 2026 Anthropic alliance said DXC would train “tens of thousands” of Claude-certified FDEs. That is announced intent, not a verified deployed headcount. Cognizant’s July 2026 release committed to 5,000 Frontier Certified Engineers and 10,000 Frontier Business Operators, and said those roles are set apart from FDEs by permanence and domain depth. Ask partner FDEs for named engineers, post-go-live ownership, and what the client team can run after the pod leaves. Sources: [Accenture](https://www.accenture.com/en/services/cloud/application-transformation/reinvention-deployed-engineering), [Deloitte](https://www.deloitte.com/us/en/services/consulting/services/forward-deployed-engineering.html), [Anthropic / DXC](https://www.anthropic.com/news/dxc-anthropic-alliance), [Cognizant](https://news.cognizant.com/2026-07-09-Cognizant-to-scale-to-5,000-Frontier-Certified-Engineers-and-10,000-Frontier-Business-Operators).

## When a buyer should not hire vendor FDEs

McGrew: if a standard product can already scale to every customer, do not adopt the FDE strategy. First Round, 24 February 2026: FDE is “definitionally an upmarket motion”; do not use it if the end state is product-led growth freemium; implementation or configuration is not FDE; if the founder wants closed deals or demos, they probably want someone closer to sales. Gartner: once scope is clear, a traditional services or partner model may be cheaper and more predictable. OpenAI: if existing capabilities already solve the problem, an FDE is typically not needed. C&T, writing as a recruiter: a company running a single AI initiative is generally better served by external deployment partners; internal teams pay off when multiple deployments are running or planned across more than one function. [First Round](https://review.firstround.com/so-you-want-to-hire-a-forward-deployed-engineer/), [C&T](https://www.christianandtimbers.com/insights/why-enterprises-are-building-internal-fde-teams)

## Reading rule

A deployment is successful when the customer can run and change the system. Implementation completion is an earlier milestone.
