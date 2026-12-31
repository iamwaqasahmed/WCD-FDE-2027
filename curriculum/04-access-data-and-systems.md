# 4. Access, data, and systems

Access is often the long pole. The learner negotiates identity, data, and a path into systems the company already runs.

Access politics, identity, de-identification, and clearance constraints live in [research/03](../research/03-the-work.md).

## Why this is taught

[Qureshi](https://nabeelqu.co/reflections-on-palantir) and [Constantin](https://sarahconstantin.substack.com/p/the-great-data-integration-schlep) treat access as the long pole. Qureshi: some 8–12 week pilots spent the whole window getting access. Constantin: it can be easier to make a multi-million dollar sale than to get the data. [OpenAI](https://openai.com/business/forward-deployed-engineering/) says strong engagements need access to the relevant systems. [AWS](https://aws.amazon.com/ai/forward-deployed-engineering/) asks for access to the environment and data within the first weeks. [Anthropic’s field notes](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build): of 15 FDEs asked about recent deployments, 14 said the needed infrastructure was not in place when work began.

## Access politics and the privilege ladder

A data owner can say no. Qureshi describes negotiating with data owners. Constantin describes security policy and internal politics blocking sharing. [AWS](https://aws.amazon.com/ai/forward-deployed-engineering/) says synthetic data can start the build while higher-privilege access clears. [Research/03](../research/03-the-work.md) records the access ladder the engagement actually uses: synthetic or de-identified data first; read-only production later; write or privileged access only for named tasks and limited time. [AWS FDE Terms](https://aws.amazon.com/legal/fde_terms/) require a Security Plan before access.

The research files do not name legal hold, snapshot versus live, or replica approval. Teach the data-owner no, the privilege ladder, and the Security Plan. If the finance problem later uses a legal or security reason for delay, that delay is course design grounded in access politics.

## Hostile data, de-identification, and lineage

The data itself is hostile: paper, scans, PDFs, and systems with no data dictionary. [Constantin](https://sarahconstantin.substack.com/p/the-great-data-integration-schlep). [LeadDev](https://leaddev.com/career-development/the-reality-of-being-a-forward-deployed-engineer-fde). The research files do not name ETL skip-and-report as an FDE craft. [OpenAI Financial Services FDE](https://jobs.ashbyhq.com/OpenAI/c90cfa58-7513-4998-a1ce-f6168dd8fc95) names lineage among audit artifacts. [Google Data Cloud FDE III](https://www.google.com/about/careers/applications/jobs/results/140180561342669510-forward-deployed-engineer-iii-data-cloud-google-cloud) names Python and SQL. The research files do not name reconciliation as an FDE craft. [Anthropic’s Morgan Stanley note](https://claude.com/resources/articles/morgan-stanley-works-with-claude) names reconciliation breaks as a volume claim. Teach SQL against the company’s records.

De-identification of PCI and PHI where the engagement requires it. [Google Data Cloud FDE III](https://www.google.com/about/careers/applications/jobs/results/140180561342669510-forward-deployed-engineer-iii-data-cloud-google-cloud) names de-identifying PCI and PHI. HIPAA methods: [45 CFR 164.514](https://www.ecfr.gov/current/title-45/section-164.514), [HHS guidance](https://www.hhs.gov/hipaa/for-professionals/special-topics/de-identification/index.html). A cloud DLP transform is not automatically Safe Harbor or expert determination. See [Google Sensitive Data Protection](https://docs.cloud.google.com/sensitive-data-protection/docs/concepts-de-identification).

The eval set changes when the extract changes. That rule follows from production-shaped evaluation in chapter 7 and from Ganesh’s production-data specimen in chapter 2.

## Identity, least privilege, and the opening request

Named identity, least privilege, row-level access, audit trails. [NIST SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) AC-2, IA-2, and AC-6 are the control catalogue. [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final): location is not trust. [HIPAA 164.312](https://www.ecfr.gov/current/title-45/section-164.312) requires unique user identification. [PCI DSS](https://www.pcisecuritystandards.org/document_library/) applies least privilege to contractors and vendors. Shared accounts break attribution. Standing admin access on day one is the opposite of least privilege. [Research/03](../research/03-the-work.md) also records MFA, SSO, and whether the FDE is in the customer directory. Qureshi: Palantir answered access fights with RBAC, row-level policies, markings, and audit trails.

Opening infrastructure request: systems, APIs, credentials, network path, test environment, SME time, security-review path, device rule, jump host. The full list is a course artifact. Supporting sources: [AWS FDE Terms](https://aws.amazon.com/legal/fde_terms/), [Anthropic infrastructure note](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build), [PAM Playbook](https://www.idmanagement.gov/playbooks/pam/), [CISA OT zero-trust guide](https://www.cisa.gov/sites/default/files/2026-04/joint-guide-adapting-zero-trust-principles-to-operational-technology_508c.pdf). The PAM playbook treats a jump box or bastion host as a dedicated workstation for privileged work.

## Ontology

Ontology is a way to make enterprise objects usable, with vendor products as specimens. [Karp’s Q2 2025 letter](https://www.palantir.com/q2-2025-letter/en/) ties Ontology to the FDE practice. [Galis and Karlsson](https://www.tandfonline.com/doi/full/10.1080/1369118X.2024.2410255) argue a Palantir ontology is political; a vendor manager said it should be ethically neutral. Teach the specimen and the critique.

## Clearance and staffing gates

Clearance, citizenship, and export control are staffing gates on some seats. [32 CFR 117.10](https://www.ecfr.gov/current/title-32/subtitle-A/chapter-I/subchapter-D/part-117/section-117.10). [Palantir U.S. Government FDSE](https://jobs.lever.co/palantir/a2e9ab0f-4dd1-4744-92b9-edc7ae393c58) requires Secret or above. [AWS National Government FDE](https://www.amazon.jobs/en/jobs/10633948/forward-deployed-engineer-aws-forward-deployed-engineering-national-government) requires U.S. citizenship and active TS/SCI. [DCSA NISP](https://www.dcsa.mil/Industrial-Security/National-Industrial-Security-Program-Oversight/). An uncleared engineer cannot remote into a classified environment. The finance company will not be classified. The learner still records the gate, because a later seat may be. Visa silence is a separate labor fact, taught in chapter 10: [FDE Dispatch](https://fdedispatch.com/forward-deployed-engineer-visa-sponsorship/).

## What the learner does

Write the opening infrastructure request. Record the privilege ladder. Name the identity the engineer will use. Record whose laptop or workstation holds customer data. De-identify where the engagement requires it.
