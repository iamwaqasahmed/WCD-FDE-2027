# Security, compliance, legal, and operational constraints of embedding engineers

Research snapshot: **30 December 2026**. This file records public constraints that apply when a vendor engineer works inside a customer’s environment, on the customer’s data, identity, and facilities. It is about **forward deployed engineering (FDE)** as a delivery model. It is not an offensive-cyber, exploit, or attack-procedure document.

The constraints below are drawn from official rules, first-party job posts and product pages, and named practitioner accounts. Deloitte’s November 2026 complaint, still at the allegation stage, is a public example of FDE playbooks and customer-implementation files being treated as trade secrets, and of a contractor accused of copying those files off a firm laptop. See [25-fourth-pass-addenda.md](25-fourth-pass-addenda.md). Secondary FDE explainer sites are cited only when they describe a commonly reported operating pattern, and they are labeled as secondary. This file is a research brief, not legal advice. Contracts, sector rules, and agency authorizations vary by customer.

Related files: [03-skills-practice-and-interviews.md](03-skills-practice-and-interviews.md), [05-critiques-ethics-and-failure-modes.md](05-critiques-ethics-and-failure-modes.md), [07-curriculum-implications.md](07-curriculum-implications.md), [11-defense-government-and-dual-use.md](11-defense-government-and-dual-use.md), [19-buyer-side-contracts-security-and-internal-fde.md](19-buyer-side-contracts-security-and-internal-fde.md). File 19 is the buyer checklist. This file is the sourced constraint record.

## Why this is a distinct FDE constraint set

An FDE is not only a remote implementer. Job posts and company pages describe embedding: the engineer works in the customer’s systems, often on site, with the customer’s identity, network, and data. That placement creates a different risk surface from a SaaS login or a slide-only consulting engagement.

OpenAI’s FDE business page says strong engagements need “access to the relevant systems.” AWS’s FDE page says the customer must commit to “Access to your environment and data within the first weeks,” and that “Synthetic data can start the build while higher-privilege access clears.” Sources: [OpenAI FDE](https://openai.com/business/forward-deployed-engineering/), [AWS FDE](https://aws.amazon.com/ai/forward-deployed-engineering/).

Practitioner accounts treat **data-access negotiation** as the core of the job. Nabeel Qureshi writes that data integration means “(a) gaining access to enterprise data, which usually means negotiating with ‘data owners’… (b) cleaning it… (c) putting it somewhere everyone can access it,” and that some 8–12 week pilots spent the whole window getting access. Sarah Constantin writes that obtaining the data is “a hard human problem,” that security policy and internal politics both block sharing, and that semiconductor customers may keep factory data off the cloud and in air-gapped facilities. Sources: [Reflections on Palantir](https://nabeelqu.co/reflections-on-palantir), [The Great Data Integration Schlep](https://sarahconstantin.substack.com/p/the-great-data-integration-schlep).

A researcher documenting FDE should therefore record, for each engagement type:

1. Who owns the identity the engineer uses.
2. What data the engineer may see, copy, or send to a model.
3. Which network path is allowed.
4. Which laptop or workstation is allowed.
5. What must be logged, retained, and handed back.
6. Who owns field-built code and what knowledge may travel to the next customer.
7. Which people-screening and visitor rules apply before the engineer is on site.

## 1. Identity, IAM, data-access negotiation, and least privilege

### Named accounts, not shared “vendor” logins

NIST SP 800-53 Rev. 5 control **AC-2 Account Management** requires organizations to define allowed account types, approve account creation, specify authorized users and privileges, monitor use, and align account disablement with termination or transfer. **IA-2** requires unique identification and authentication of organizational users. **AC-6 Least Privilege** allows only the accesses necessary to accomplish assigned tasks, including for processes acting on behalf of users. Sources: [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final), [SP 800-53 PDF](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf).

HIPAA’s Security Rule requires **unique user identification** so activity can be tracked to a person, plus procedures to verify that a person seeking access to electronic protected health information is the one claimed. Source: [45 CFR 164.312](https://www.ecfr.gov/current/title-45/section-164.312).

PCI DSS v4.0.1 Requirement 7 applies need-to-know and least-privilege access to “employees, contractors, consultants, and internal and external vendors,” and requires access-control systems set to deny by default. The official current standard is listed in the PCI SSC Document Library. Sources: [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/), [PCI SSC: PCI DSS v4.0.1 published](https://blog.pcisecuritystandards.org/just-published-pci-dss-v4-0-1).

**Researcher constraint:** document whether the FDE receives a named customer identity, a vendor-federated identity, or a shared service account. Shared accounts break attribution. Standing admin access on day one is the opposite of least privilege.

### Least privilege is a negotiation, not a slogan

Qureshi writes that Palantir treated data-access fights as partly genuine security concerns, and that platform controls such as role-based access, row-level policies, security markings, and audit trails were part of making integration acceptable. Constantin writes that vendors must meet security requirements to move data out of a “blessed zone,” or to get their own computers approved to enter that zone. Sources: [Qureshi](https://nabeelqu.co/reflections-on-palantir), [Constantin](https://sarahconstantin.substack.com/p/the-great-data-integration-schlep).

AWS’s public FDE FAQ says everything runs in the customer environment “under your identity, network, and security controls,” that “every agent has its own identity and permissions,” and that the customer “approve[s] at defined gates.” Source: [AWS FDE](https://aws.amazon.com/ai/forward-deployed-engineering/).

Google Cloud’s Data Cloud FDE III posting lists, as a responsibility, building “the access controls that let custom agents act on trusted data.” Source: [Google FDE III, Data Cloud](https://www.google.com/about/careers/applications/jobs/results/140180561342669510-forward-deployed-engineer-iii-data-cloud-google-cloud).

**Researcher constraint:** record the access ladder the engagement actually uses: synthetic or de-identified data first; read-only production later; write or privileged access only for named tasks and limited time. AWS states this sequencing publicly. Do not assume every customer follows it.

### Zero trust: location is not trust

NIST SP 800-207 states that zero trust “assumes there is no implicit trust granted to assets or user accounts based solely on their physical or network location… or based on asset ownership,” and that authentication and authorization of both subject and device are discrete functions performed before a session. Source: [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final).

**Researcher constraint:** an FDE sitting in the customer office, or connected by VPN, is still an external identity unless the customer has granted equivalent status and the needed privileges. Physical presence does not replace IAM.

### Privileged access is a separate control plane

The U.S. federal Privileged Identity Playbook says privileged users should get least privilege, preferably just-in-time access; that PAM can sit between the user and the resource and provide vaulting, session recording, and account checkout; and that a dedicated workstation may be called a privileged access workstation, jump box, or bastion host. Source: [IDManagement PAM Playbook](https://www.idmanagement.gov/playbooks/pam/).

CISA’s identity-and-access guidance likewise treats privileged accounts as needing separate management, including temporary privileged provisioning. Source: [CISA IAM best practices for administrators](https://www.cisa.gov/sites/default/files/2023-12/ESF%20IDENTITY%20AND%20ACCESS%20MANAGEMENT%20RECOMMENDED%20BEST%20PRACTICES%20FOR%20ADMINISTRATORS%20PP-23-0248%5F508C.pdf).

**Researcher constraint:** document whether production changes require a privileged session, a customer approver, and a recorded session. FDE “move fast” culture collides with this control unless the engagement designs for it.

## 2. VPC, private deployments, air gap, FedRAMP, IL5/IL6, ATO, and RMF

### Deployment topology changes the job

Public FDE posts now name constrained environments explicitly. SpaceXSI’s Public Sector FDE posting requires experience navigating **Authority to Operate (ATO)** processes and data-access restrictions, and prefers familiarity with **FedRAMP, DoD Impact Levels, and air-gapped environments**. It also asks for reusable architectures for GovCloud, on-premises, and disconnected deployments. Source: [SpaceXSI FDE, Public Sector](https://job-boards.greenhouse.io/spacex/jobs/8957186002).

Navi AI’s defense FDE posting lists “Controlled unclassified information, restricted networks, government computers without admin rights, older hardware, MFA, audit trails and accreditation.” Source: [Navi AI FDE, Defense](https://jobs.ashbyhq.com/navi/b5d57289-83fa-45fd-9301-3cb0873e385e).

Vannevar’s FDE posting requires experience deploying software compliant with **DoD Risk Management Framework (RMF)** and interfacing with government IdAM, SIEM, and cross-domain solutions. Source: [Vannevar FDE](https://job-boards.greenhouse.io/vannevarlabs/jobs/4172631007-27).

**Researcher constraint:** classify the engagement topology before judging speed. Public SaaS, customer VPC or private cloud, on-premises, and air gap are different jobs. Constantin’s semiconductor example is the commercial version of the same constraint: some customers will not put factory data on the public cloud.

### Air gap

NIST’s glossary, citing CNSSI 4009-2022, defines an **air gap** as an interface between two systems at which they are not connected physically and any logical connection is not automated; data moves only manually, under human control. Source: [NIST CSRC: air gap](https://csrc.nist.gov/glossary/term/air_gap).

**Researcher constraint:** in an air-gapped or disconnected environment, package updates, model weights, telemetry, and remote debugging are constrained by the customer’s transfer process. Document the approved transfer path. Do not assume internet package installs or vendor-hosted observability.

### VPC and private connectivity

A virtual private cloud is a customer-controlled private network in a public cloud. FDE work in that model usually still requires the customer’s identity, private endpoints, and approved remote-access path. NIST SP 800-53 **AC-17 Remote Access** requires documented usage restrictions and connection requirements for each remote-access type, and authorization of each type before connections are allowed. Source: [NIST SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final).

AWS states that FDE systems run in the customer’s own AWS environment and account, and that customer data “never leaves the customer's governance framework.” Source: [AWS $1B FDE announcement](https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers).

**Researcher constraint:** “private deployment” is not one architecture. Record whether the system runs in the vendor tenant, the customer VPC, a government cloud region, on-premises, or disconnected hardware.

### ATO and RMF

NIST defines an **authorization to operate** as the official management decision by a senior federal official to authorize operation of an information system and to explicitly accept residual risk, for a specified period and under stated terms. Source: [NIST CSRC: authorization to operate](https://csrc.nist.gov/glossary/term/authorization_to_operate).

NIST SP 800-37 Rev. 2 describes the Risk Management Framework. In the Authorize step, the authorizing official decides whether risk is acceptable; that decision cannot be delegated. Source: [NIST SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final), [SP 800-37 PDF](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-37r2.pdf).

**Researcher constraint:** an FDE can build a working system and still be blocked from production until the customer’s authorizing official accepts the risk. Accreditation artifacts, inherited controls, and continuous monitoring are part of delivery, not paperwork after the demo.

### FedRAMP

FedRAMP is the U.S. government-wide program for standardized, reusable cloud-security assessment. GSA describes it as a standardized approach to security assessment for cloud products and services. FedRAMP.gov, as of this snapshot, reports 581 certified offerings, including 51 FedRAMP 20x certified offerings, and notes that the FedRAMP Authorization Act sunsets on **23 December 2027** unless reauthorized. Sources: [FedRAMP.gov](https://www.fedramp.gov/), [GSA FedRAMP](https://www.gsa.gov/technology/government-it-initiatives/fedramp).

**Researcher constraint:** a FedRAMP authorization of a cloud service is not the same thing as a customer ATO for the FDE-built system running on that service. Document both layers. Re-check FedRAMP process names and baselines before teaching them as current; the program changed during 2025–2026.

### DoD Impact Levels 5 and 6

DoD cloud impact levels are a Department construct for hosting DoD information. DISA’s December 2025 Cloud Connection Process Guide still treats IL4/IL5 as unclassified connection paths and IL6 as the classified SECRET path, and points readers to the current DoD Cloud SRG. Source: [DoD Cloud Connection Process Guide, December 2025](https://dl.dod.cyber.mil/wp-content/uploads/cloud/pdf/DoD%20Cloud%20CPG%20Final%2019%20Dec%202025.pdf). The older 2017 Cloud Computing SRG remains online and is historically useful, but it is not the current control catalog. Source: [DISA cloud SRG archive page](https://dl.dod.cyber.mil/wp-content/uploads/cloud/).

The current catalog retrieved on 30 December 2026 is the DISA Cloud Service Provider SRG, Version 1, Release 7, 30 June 2026, from the official zip `U_Cloud_Computing_Y26M06_SRG.zip`. The CSP PDF SHA-256 matched a public STIG-library copy of the same file. The SRG says: “Impact Level 5 accommodates nonpublic, unclassified NSS/NSI”; “NSS information must be implemented in Impact Level 5 CSOs”; “Impact Level 6 is reserved for the storage and processing of information classified up to SECRET”; and “Impact Level 6 CSO infrastructure is a SECRET enclave.” IL6 CSP personnel with access to classified systems or information “must be U.S. Citizens.” Sources: [DISA SRG zip](https://dl.dod.cyber.mil/wp-content/uploads/stigs/zip/U_Cloud_Computing_Y26M06_SRG.zip), [library copy of the same CSP PDF](https://newroman.net/stigs/U_SRG-STIG_Library_2026-09-30/U_Cloud_Computing_Y26M06_SRG/U_Cloud_Service_Provider_V1R7_SRG.pdf).

Microsoft’s public IL6 page, summarizing DISA SRG language, states that IL6 is reserved for information classified up to SECRET; that IL6 processing is limited to DoD or federal community clouds; that IL6 infrastructure is treated as a SIPRNet enclave; and that CSP personnel with access to IL6 data face extra U.S. citizenship restrictions. Source: [Azure DoD IL6](https://learn.microsoft.com/en-us/azure/compliance/offerings/offering-dod-il6). Treat vendor compliance pages as secondary to the current DISA SRG.

AWS GovCloud (US) is documented as isolated regions for FedRAMP High and DoD SRG Impact Levels 4 and 5, administered by U.S. citizens, with customer responsibility for access control inside the account. Azure Government is documented as physically isolated U.S. datacenters with contractual commitments on U.S. data storage and screened U.S. persons. Sources: [AWS GovCloud](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/whatis.html), [Azure Government](https://learn.microsoft.com/en-us/azure/azure-government/documentation-government-welcome).

**Researcher constraint:** IL5 and IL6 change who may administer the environment, where data may sit, and which network the engineer may use. A commercial FDE laptop and a commercial cloud tenant are usually the wrong starting assumptions.

### CUI, NIST SP 800-171, and CMMC status

NIST SP 800-171 Rev. 3 sets recommended requirements for protecting CUI in nonfederal systems. DFARS 252.204-7012 requires contractors to provide adequate security on covered contractor information systems, including NIST SP 800-171 where applicable. NIST SP 800-171 also addresses **use of external systems**, including contractor-managed systems. Sources: [NIST SP 800-171 Rev. 3](https://csrc.nist.gov/pubs/sp/800/171/r3/final), [DFARS 252.204-7012](https://www.ecfr.gov/current/title-48/chapter-2/subchapter-H/part-252/subpart-252.2/section-252.204-7012).

CMMC is the program that maps contractor safeguarding of FCI and CUI to assessment levels. On **13 July 2026** the Department of War announced immediate suspension of CMMC Phase II requirements, originally scheduled for 10 November 2026. Phase I self-assessment requirements remain in place. The 13 July release and the About CMMC page say that during the interim the Department will enforce NIST SP 800-171 Rev. 2 through self-assessments and select government-led assessments. The 13 July implementation memo limits solicitations to CMMC Level 1 (Self) or Level 2 (Self) and says DFARS 252.204-7012 remains in effect. Sources: [DoD CIO CMMC](https://dodcio.defense.gov/cmmc/), [About CMMC](https://dodcio.defense.gov/CMMC/About/), [DoW release, 13 July 2026](https://www.war.gov/News/Releases/Release/Article/4542329/forging-the-arsenal-of-freedom-department-of-war-suspends-cmmc-phase-ii-require/), [implementation memo](https://dowcio.war.gov/Portals/0/Documents/Library/ImplementingSuspensionCMMC-PhaseII.pdf), [32 CFR Part 170](https://www.ecfr.gov/current/title-32/subtitle-A/chapter-I/subchapter-G/part-170).

**Researcher constraint:** a vendor FDE who processes CUI on a vendor laptop may pull that laptop into the contractor’s CUI boundary. Document whether work is allowed only on government or customer systems.

## 3. Healthcare, finance, privacy law, and data residency

### Healthcare: PHI, HIPAA, BAAs, minimum necessary

HIPAA applies to covered entities and, for specified duties, to business associates. HHS defines a business associate as a person, other than a workforce member, who creates, receives, maintains, or transmits PHI for a covered entity, including IT contractors whose support work requires that access. A written business associate agreement is required before PHI is disclosed for those services. Cloud providers that store or process ePHI are business associates even if they hold only encrypted data and lack the key. Sources: [HHS: Business Associates](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/business-associates/index.html), [HHS: HIPAA and Cloud Computing](https://www.hhs.gov/hipaa/for-professionals/special-topics/health-information-technology/cloud-computing/index.html), [45 CFR 160.103](https://www.ecfr.gov/current/title-45/section-160.103).

The Privacy Rule’s **minimum necessary** standard requires reasonable efforts to limit PHI to what is needed for the purpose. The Security Rule requires workforce clearance, access authorization, unique user IDs, audit controls, and facility/visitor controls. Sources: [45 CFR 164.502](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-E/section-164.502), [45 CFR 164.308](https://www.ecfr.gov/current/title-45/section-164.308), [45 CFR 164.312](https://www.ecfr.gov/current/title-45/section-164.312), [45 CFR 164.310](https://www.ecfr.gov/current/title-45/section-164.310).

HHS recognizes two de-identification methods: expert determination, and Safe Harbor removal of specified identifiers. De-identified information is no longer PHI, but HHS notes that even properly de-identified data can retain a small re-identification risk. Sources: [45 CFR 164.514](https://www.ecfr.gov/current/title-45/section-164.514), [HHS de-identification guidance](https://www.hhs.gov/hipaa/for-professionals/special-topics/de-identification/index.html).

OpenAI states that it can sign BAAs for API use involving PHI, and that ChatGPT for Healthcare is designed to support HIPAA compliance. Source: [OpenAI enterprise privacy](https://openai.com/enterprise-privacy/).

Hippocratic AI’s FDE posting describes embedding at a health-system client site, grounding agents in customer clinical data, and integrating with EHRs such as Epic, Cerner, and Athena. Source: [Hippocratic AI FDE](https://jobs.ashbyhq.com/Hippocratic%20AI/9b5f6c02-2e3a-4b74-9416-2a59a598b84b).

**Researcher constraint:** if the FDE can see PHI, document BAA coverage, minimum-necessary access, unique IDs, audit logs, and whether prototypes use de-identified or synthetic data. “The engineer is only helping” does not remove business-associate status if the vendor creates, receives, maintains, or transmits PHI.

### Finance: PCI DSS, SOX, GLBA, and third-party risk

PCI DSS is the card-industry standard for protecting cardholder data. Requirement 7 restricts access by business need to know and applies to vendors and contractors. The current published version is PCI DSS v4.0.1. Sources: [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/), [PCI SSC v4.0.1 notice](https://blog.pcisecuritystandards.org/just-published-pci-dss-v4-0-1).

Sarbanes-Oxley Section 404 requires public-company management to assess internal control over financial reporting. If an FDE-built workflow changes a financially relevant system, access, change control, and evidence become part of the customer’s ICFR story. Source: [15 U.S.C. 7262](https://uscode.house.gov/us/usc/t15/s7262/).

The FTC Safeguards Rule requires covered financial institutions to oversee service providers that receive or can access customer information: select capable providers, bind them by contract, and periodically assess them. Source: [16 CFR Part 314](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-314), [16 CFR 314.4](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-314/section-314.4).

The 2023 interagency third-party guidance from the Federal Reserve, FDIC, and OCC states that using a third party does not diminish a banking organization’s responsibility to operate safely and in compliance, and that contracts, due diligence, and ongoing monitoring are part of that duty. Sources: [Federal Reserve third-party guidance](https://www.federalreserve.gov/frrs/guidance/interagency-guidance-on-third-party-relationships.htm), [OCC Bulletin 2023-17](https://www.occ.gov/news-issuances/bulletins/2023/bulletin-2023-17.html).

No public FDE-specific buyer security questionnaire was found. Banks already use ordinary third-party instruments. Shared Assessments SIG standardizes vendor questionnaires; it is not free. CSA CAIQ v4.1, released 27 January 2026, is a yes/no questionnaire mapped to the Cloud Controls Matrix. AWS FDE Terms replace a generic questionnaire with a mutually approved Security Plan before production access. Secondary FDE training pages that say engagements “typically” face SIG or CAIQ are explainers, not buyer evidence. [Shared Assessments SIG](https://sharedassessments.org/about-sig/), [CSA CAIQ v4.1](https://cloudsecurityalliance.org/artifacts/star-level-1-security-questionnaire-caiq-v4-1), [AWS FDE Terms](https://aws.amazon.com/legal/fde_terms/)

OpenAI’s Financial Services FDE posting is the clearest 2026 lab specimen of this constraint set. It requires work with Security, Legal, and GRC; launch criteria that include controls, audit artifacts, and acceptance thresholds; and building “in sensitive data environments where access controls, data lineage, explainability, and failure modes shape architecture.” OpenAI’s Life Sciences FDE posting adds “inspection readiness with audit trails and traceable evidence.” Coinbase’s internal Finance FDE post names SOX compliance, segregation of duties, and human-in-the-loop controls as first-class design concerns. Sources: [OpenAI FDE, Financial Services](https://jobs.ashbyhq.com/OpenAI/c90cfa58-7513-4998-a1ce-f6168dd8fc95), [OpenAI FDE, Life Sciences](https://jobs.ashbyhq.com/openai/218c0b55-53bd-4df6-805d-321a8c2e7db7), [Coinbase Finance FDE](https://www.coinbase.com/careers/positions/8072932).

**Researcher constraint:** in banks, insurers, and payment firms, document model-risk or GRC review, audit artifacts, change windows, and whether the FDE may touch systems in PCI or financial-reporting scope. A working agent is not a launched system until those gates pass.

### Insurance: NAIC AI bulletin

The NAIC Model Bulletin on Use of Artificial Intelligence Systems by Insurers was adopted 4 December 2023. It is a bulletin, not a model law. Insurers are expected to keep a written AIS Program covering governance, risk management, internal controls, and third-party oversight. The NAIC adoption map, status 3 December 2026, lists adoption in 30 jurisdictions. California, Colorado, and New York have separate insurance-specific AI rules or guidance. Health plans that are HIPAA covered entities also face BAA and PHI duties. Sources: [NAIC bulletin PDF](https://content.naic.org/sites/default/files/inline-files/2023-12-4%20Model%20Bulletin_Adopted_0.pdf), [adoption map, 3 Dec 2026](https://content.naic.org/sites/default/files/legal-adoption-map-ai-model-bulletin.pdf).

### Legal: ABA Formal Opinion 512

ABA Formal Opinion 512, 29 July 2024, says lawyers using generative AI must protect confidentiality under Model Rule 1.6. Before inputting information relating to a representation into a self-learning GAI tool, informed client consent is required unless an exception applies. A vendor legal engineer or FDE who sees client matter files inherits that confidentiality problem through the firm. Source: [Opinion 512 PDF](https://www.law.berkeley.edu/wp-content/uploads/archive/2025/12/ABA-Formal-Opinion-512-2024-07-29.pdf).

### GDPR

GDPR Article 5 requires purpose limitation, data minimisation, and integrity and confidentiality. Article 28 requires a processor contract covering documented instructions, confidentiality of authorized persons, security, subprocessors, deletion or return, and audit rights. Article 44 restricts transfers of personal data to third countries unless Chapter V conditions are met. Standard contractual clauses are one transfer tool. Sources: [GDPR, EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679), [SCCs Decision 2021/914](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32021D0914), [European Commission GDPR principles](https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/principles-gdpr_en).

**Researcher constraint:** an FDE who copies EU personal data onto a vendor laptop, a vendor tenant, or a model endpoint outside the approved region may create a processor or transfer issue. Document the customer’s controller/processor roles, subprocessors, and approved regions before any extract.

### India DPDP

The DPDP Act, 2023 defines a Data Fiduciary as the party that determines purpose and means, and a Data Processor as a party that processes on the fiduciary’s behalf. The fiduciary remains responsible for processing done by a processor and may engage a processor only under a valid contract. Section 16 lets the Central Government restrict transfers to notified countries; other Indian laws may impose stricter limits. Source: [DPDP Act, 2023 PDF](https://www.meity.gov.in/static/uploads/2024/02/Digital-Personal-Data-Protection-Act-2023.pdf).

The DPDP Rules, 2025 were notified on 13 November 2025. Rule 1 staggers commencement: Rules 1, 2, and 17–21 on publication; Rule 4 one year later; Rules 3, 5–16, 22, and 23 eighteen months later. Rule 6, when in force, requires reasonable security safeguards including encryption or masking, access control, logs, backups, one-year log retention unless another law requires otherwise, and processor-contract safeguards. Rule 15 addresses transfer outside India, subject to Central Government requirements. A Significant Data Fiduciary may also face localization of specified personal data. Sources: [DPDP Rules, 2025 PDF](https://www.meity.gov.in/static/uploads/2025/11/53450e6e5dc0bfa85ebd78686cadad39.pdf), [MeitY DPDP Rules page](https://www.meity.gov.in/documents/act-and-policies/digital-personal-data-protection-rules-2025-gDOxUjMtQWa).

As of **30 December 2026**, Rule 4 has reached its one-year commencement date of 13 November 2026. The eighteen-month tranche, including Rules 6 and 15, is scheduled for 13 May 2027 and is not yet in force. Researchers should date any DPDP operational claim and re-check commencement.

RBI’s 2018 payment-data storage directive required payment-system data to be stored in India, with limited foreign-leg exceptions. That is a sector rule, separate from DPDP. Sources: [RBI notification](https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=11244), [RBI FAQs](https://www.rbi.org.in/Commonperson/english/scripts/FAQs.aspx?Id=2995).

**Researcher constraint:** India work needs both the privacy statute and any sector localization rule. Payment data and ordinary personal data are not the same legal object.

### Data residency and personnel location

Cloud providers now sell residency and personnel controls as products. Google Assured Workloads documents data residency as control over where Customer Data is stored at rest, with optional personnel and sovereignty controls, and notes that some resources cannot be location-restricted. Sources: [Assured Workloads data residency](https://docs.cloud.google.com/assured-workloads/docs/data-residency), [Assured Workloads data boundaries](https://docs.cloud.google.com/assured-workloads/docs/data-boundaries).

GovCloud and Azure Government add U.S.-person administration constraints for certain government and export-controlled workloads. Sources above.

**Researcher constraint:** residency is not only a storage-region checkbox. Record where prompts, logs, embeddings, support access, and FDE laptops may process the data. Resource names and metadata can also leak restricted information; Azure Government documentation warns against putting sensitive data in resource names.

## 4. Customer laptop vs vendor laptop, jump hosts, and audit logs

### No single public FDE standard for the laptop

This pass did **not** find a first-party OpenAI, AWS, Google, or Microsoft FDE page that states a universal rule of “always use the customer laptop” or “always use the vendor laptop.” What public sources do show is a set of customer-controlled constraints:

- Navi AI: government computers without admin rights.
- EdgeRunner AI FDE: packaging desktop software onto government-managed endpoints; Iron Bank / Platform One / IL4/IL5/IL6; RMF.
- NIST SP 800-171: restrictions on external systems, including contractor systems.
- HIPAA workstation-use and workstation-security standards, plus device-and-media controls for hardware that contains ePHI.
- IDManagement: dedicated privileged workstations, jump boxes, or bastion hosts.
- CISA: bastion or jump hosts as controlled entry points, with logging.
- AWS FDE Terms: the customer must provide equipment as reasonably necessary. The Terms do not name whose laptop is used.

Sources: [Navi AI FDE](https://jobs.ashbyhq.com/navi/b5d57289-83fa-45fd-9301-3cb0873e385e), [EdgeRunner FDE](https://jobs.ashbyhq.com/edgerunner-ai/3b2b46af-23e6-44bf-ac0a-f068423d8550), [NIST SP 800-171](https://csrc.nist.gov/pubs/sp/800/171/r3/final), [45 CFR 164.310](https://www.ecfr.gov/current/title-45/section-164.310), [PAM Playbook](https://www.idmanagement.gov/playbooks/pam/), [CISA AA25-212A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-212a), [AWS FDE Terms](https://aws.amazon.com/legal/fde_terms/).

Secondary FDE explainers describe three common patterns: vendor laptop plus customer VPN; customer-issued laptop or VDI; and jump host or bastion in front of private systems. Those pages are operating folklore, not regulation. Examples: [Harun R. Rayhan, VPNs and private networks](https://harun.dev/roadmaps/forward-deployed-engineering/customer-environments/vpns-and-private-networks), [SuperML, working on customer infrastructure](https://superml.org/tutorials/fde-secure-on-prem).

**Researcher constraint:** document the actual device rule for the engagement. The important questions are: whose disk holds customer data; whether the device is managed by customer MDM; whether admin rights exist; whether USB and clipboard are allowed; and whether the vendor laptop is an “external system” under the customer’s CUI or PHI policy.

### Jump hosts and remote access

NIST AC-17 requires each remote-access type to be authorized and constrained. The federal PAM playbook treats jump boxes and bastion hosts as dedicated workstations for privileged work. CISA’s OT zero-trust guide recommends hardened jump hosts as the sole remote-access entry point, with MFA, monitoring, and session recording where appropriate. Sources: [NIST SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final), [PAM Playbook](https://www.idmanagement.gov/playbooks/pam/), [CISA/DoW/DOE OT zero trust guide](https://www.cisa.gov/sites/default/files/2026-04/joint-guide-adapting-zero-trust-principles-to-operational-technology_508c.pdf).

**Researcher constraint:** record the approved path: customer VPN, VDI, jump host, or on-site only. An unapproved remote path is an operational constraint even if the code works.

### Audit logs

HIPAA requires audit controls that record and examine activity in systems that contain or use ePHI, and unique user identification so activity can be tracked. NIST AU-2 covers event logging. DPDP Rule 6, when in force, requires visibility into access through logs, monitoring, and review, and one-year retention unless another law requires otherwise. PCI and SOX-relevant systems likewise depend on attributable logs. Sources: [45 CFR 164.312](https://www.ecfr.gov/current/title-45/section-164.312), [NIST SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final), [DPDP Rules](https://www.meity.gov.in/static/uploads/2025/11/53450e6e5dc0bfa85ebd78686cadad39.pdf).

AWS’s FDE page says guardrails, evals, and an audit trail are built in from day one. OpenAI’s financial-services FDE post requires audit artifacts as launch criteria. Sources: [AWS FDE](https://aws.amazon.com/ai/forward-deployed-engineering/), [OpenAI FS FDE](https://jobs.ashbyhq.com/OpenAI/c90cfa58-7513-4998-a1ce-f6168dd8fc95).

**Researcher constraint:** FDE work that cannot be attributed to a named identity, or that happens on an unlogged path, will fail regulated-customer review. Document what is logged: login, data query, prompt, tool call, code change, and privileged session.

## 5. IP ownership of field-built code, work-for-hire, and residual knowledge

### Work-for-hire does not automatically give the customer the code

Under U.S. copyright law, a work made for hire is either a work prepared by an **employee within the scope of employment**, or a specially commissioned work in one of nine listed categories **and** a signed writing. For a work made for hire, the employer or commissioning party is the author and, unless a signed writing says otherwise, owns the copyright. Sources: [17 U.S.C. 101](https://uscode.house.gov/us/usc/t17/s101/), [17 U.S.C. 201](https://uscode.house.gov/us/usc/t17/s201/), [Copyright Office Circular 30](https://copyright.gov/circs/circ30.pdf).

A vendor FDE is ordinarily the **vendor’s** employee. The default copyright owner of that employee’s work is therefore the vendor, not the customer. Transfer of copyright ownership, other than by operation of law, is not valid unless it is in a writing signed by the owner. Source: [17 U.S.C. 204](https://uscode.house.gov/us/usc/t17/s204/).

*Community for Creative Non-Violence v. Reid* holds that “employee” in the work-for-hire definition follows common-law agency principles. An independent contractor is not an employee merely because the hiring party directs the result. Source: [CCNV v. Reid, 490 U.S. 730](https://www.law.cornell.edu/supremecourt/text/490/730).

Software written by a vendor employee for a customer is therefore usually vendor-owned unless the contract assigns or licenses it. Calling the engagement “work for hire” in conversation does not, by itself, make commissioned software a work made for hire. Software is not one of the nine commissioned-work categories in 17 U.S.C. 101.

**Researcher constraint:** document four layers separately: vendor background IP; customer background IP and data; newly written engagement code; and reusable patterns the vendor wants to take to the next customer. Gartner’s September 2026 FDE guidance tells buyers to specify IP ownership, knowledge transfer, and exit before signing. Source: [Gartner FDE prediction](https://www.gartner.com/en/newsroom/press-releases/2026-09-29-gartner-predicts-70-percent-of-enterprises-will-abandon-agentic-ai-built-by-vendor-forward-deployed-engineering-by-2028).

### Residual knowledge and trade secrets

U.S. federal trade-secret law defines a trade secret as information that derives value from not being generally known and that the owner has taken reasonable measures to keep secret. Misappropriation includes use or disclosure of a trade secret acquired under a duty of secrecy. Source: [18 U.S.C. 1839](https://uscode.house.gov/us/usc/t18/s1839/).

“Residual knowledge” is a contract concept, not a statutory FDE right. NDAs sometimes allow use of general ideas retained in unaided memory. That clause does not erase trade-secret duties, and it does not authorize taking customer documents, code, prompts, or datasets to the next account. Legal commentary on residuals is secondary; the binding texts are the NDA, the services agreement, and trade-secret law.

The Register, reporting Gartner analyst Mukul Saha in October 2026, described the FDE IP tension in buyer language: vendors learn during implementation and take some knowledge back to improve the product, but sharing one customer’s competitive advantage with another would be an IP violation. Source: [The Register, 22 October 2026](https://www.theregister.com/ai-and-ml/2026/10/22/vendors-asking-forward-deployed-engineers-to-make-good-on-trillion-dollar-ai-bet/5304366).

Qureshi’s footnote is the vendor-side counterpart: Palantir’s position, as he states it, is that customer data stays with the customer. Source: [Qureshi](https://nabeelqu.co/reflections-on-palantir).

**Researcher constraint:** separate three things that FDE marketing often blurs: (1) customer confidential information and trade secrets; (2) generalized engineering skill; (3) product feedback the vendor is contractually allowed to reuse. Document the contract language, not the slogan.

### Microsoft’s 2026 IP-protection language

Microsoft’s Frontier Company announcement says embedding experts at customers must protect customer intelligence. The non-negotiable principle, as written: “a customer’s IQ is protected. Their data, their IP, their competitive advantage — none of it is used to train models in ways that commoditize what differentiates them in their industry.” The Frontier Company site adds: “What you build stays yours. Your company’s IQ—your data, IP, and competitive advantage—stay protected and are never used to train models that power someone else’s competitive advantage.” Sources: [Microsoft blog, 2 July 2026](https://blogs.microsoft.com/blog/2026/07/02/microsoft-frontier-company-ai-engineering-that-amplifies-and-protects-your-intelligence/), [Microsoft Frontier Company](https://www.microsoft.com/en-us/frontier-company).

These are Microsoft’s public commitments. They are not a substitute for the customer’s contract, and they do not by themselves assign copyright in field-built code.

OpenAI’s enterprise privacy page is a related, narrower commitment: by default, OpenAI does not train models on business data from named enterprise and API products; customers own inputs and outputs where law allows. Source: [OpenAI enterprise privacy](https://openai.com/enterprise-privacy/).

## 6. Background checks, clearance, and visitor access

### Commercial background checks

U.S. employers that use third-party consumer reports for hiring must follow the Fair Credit Reporting Act: standalone written disclosure, written authorization, and pre-adverse and adverse-action notices. Source: [15 U.S.C. 1681b](https://uscode.house.gov/us/usc/t15/s1681b/).

OpenAI’s FDE posting states that background checks are administered in accordance with applicable law, and that some roles involve access to secure systems and confidential information. Google’s Data Cloud FDE posting includes Fair Chance notices for San Francisco and California applicants. Sources: [OpenAI FS FDE](https://jobs.ashbyhq.com/OpenAI/c90cfa58-7513-4998-a1ce-f6168dd8fc95), [Google Data Cloud FDE III](https://www.google.com/about/careers/applications/jobs/results/140180561342669510-forward-deployed-engineer-iii-data-cloud-google-cloud).

FFIEC outsourcing guidance lists criminal background checks of service-provider principals, where appropriate, as a due-diligence item. Source: [FFIEC due diligence](https://ithandbook.ffiec.gov/it-booklets/outsourcing-technology-services/risk-management/service-provider-selection/due-diligence/).

**Researcher constraint:** customer onboarding may add a second screening after the vendor’s hiring check. Document both. A vendor background check does not automatically satisfy a hospital, bank, or government customer.

### Clearance and citizenship

Classified FDE work is gated by the National Industrial Security Program. DCSA administers NISP; the NISPOM is published as 32 CFR Part 117. A contractor employee needs a favorable eligibility determination, a valid need-to-know, and the other NISPOM conditions before classified access. Clearance is not a cache of spare staff: contractors must limit eligibility requests to the minimum necessary. Sources: [DCSA NISP](https://www.dcsa.mil/Industrial-Security/National-Industrial-Security-Program-Oversight/), [32 CFR 117.10](https://www.ecfr.gov/current/title-32/subtitle-A/chapter-I/subchapter-D/part-117/section-117.10), [CDSE personnel-clearance guide](https://www.cdse.edu/Portals/124/Documents/student-guides/IS142-guide.pdf).

Live FDE posts show the ladder: AWS National Government FDE requires U.S. citizenship and active TS/SCI, with polygraph if the role requires it. Vannevar requires active TS/SCI. SpaceXSI Public Sector prefers an active clearance and states ITAR eligibility limits. Navi AI requires U.S. citizenship. Sources: [AWS National Government FDE](https://www.amazon.jobs/en/jobs/10633948/forward-deployed-engineer-aws-forward-deployed-engineering-national-government), [Vannevar](https://job-boards.greenhouse.io/vannevarlabs/jobs/4172631007-27), [SpaceXSI Public Sector](https://job-boards.greenhouse.io/spacex/jobs/8957186002), [Navi AI](https://jobs.ashbyhq.com/navi/b5d57289-83fa-45fd-9301-3cb0873e385e).

**Researcher constraint:** citizenship, export-control status, and clearance are staffing constraints, not HR footnotes. An uncleared FDE cannot “just remote in” to a classified environment.

### Visitor and facility access

NIST SP 800-53 **PE-2** requires a list of people authorized for facility access, credentials, periodic review, and removal when access is no longer needed. **PE-3** requires verification of authorization, physical-access logs, and escort and control of visitors. HIPAA facility-access rules include visitor control. PCI DSS v4.0.1 added a “Visitor” definition, which is a signal that visitor handling is in scope for cardholder environments. Sources: [NIST SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final), [45 CFR 164.310](https://www.ecfr.gov/current/title-45/section-164.310), [PCI SSC v4.0.1 notice](https://blog.pcisecuritystandards.org/just-published-pci-dss-v4-0-1).

**Researcher constraint:** on-site FDE work needs badge lead time, escort rules, photography and recording limits, and a process to recover badges and disable accounts at exit. Embedding is a physical-access event as well as a logical-access event.

## 7. Named 2026 sources the brief was asked to cover

### OpenAI Financial Services FDE post

Live NYC posting, fetched 30 December 2026. Constraints stated on the page: regulated financial environments; correctness, latency, explainability, and control; work with Security, Legal, and GRC; launch criteria including controls and audit artifacts; sensitive-data environments shaped by access controls, data lineage, explainability, and failure modes; travel up to 50%. Source: [OpenAI FDE, Financial Services](https://jobs.ashbyhq.com/OpenAI/c90cfa58-7513-4998-a1ce-f6168dd8fc95).

### Google Data Cloud FDE de-identification

The Data Cloud FDE III posting lists: “Stand up working proofs with customers’ data, including de-identifying sensitive data (e.g., PCI, PHI).” Source: [Google FDE III, Data Cloud](https://www.google.com/about/careers/applications/jobs/results/140180561342669510-forward-deployed-engineer-iii-data-cloud-google-cloud).

Google’s Sensitive Data Protection documentation describes de-identification as masking, tokenizing, or otherwise transforming sensitive data for analytics, machine learning, and testing, including staging production data into non-production. The same documentation warns that built-in detectors “can’t guarantee compliance with regulatory requirements.” Sources: [De-identification concepts](https://docs.cloud.google.com/sensitive-data-protection/docs/concepts-de-identification), [De-identifying sensitive data](https://docs.cloud.google.com/sensitive-data-protection/docs/deidentify-sensitive-data).

**Researcher constraint:** de-identification is a job duty on this Google posting, and a regulated method under HIPAA if the data is PHI. A cloud DLP transform is not automatically Safe Harbor or expert determination.

### AWS FDE self-sufficiency

AWS’s 30 June 2026 announcement, updated 19 November 2026, says the model is designed so customers are self-sufficient when a deployment ends. Customer engineers move “from observers to co-builders to autonomous operators.” Customers leave with deployed systems, knowledge graphs, runbooks, architecture documentation, and trained internal champions. A semantic layer is deployed into the customer’s own AWS account so domain expertise lives in customer code. Security claims include hardware-based isolation, encryption, and customer data that never leaves the customer’s governance framework. The FDE product page adds identity, network, and security controls; audit trail; customer approval gates; and a requirement that the customer team show it can operate and secure the system before handoff. Sources: [AWS announcement](https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers), [AWS FDE](https://aws.amazon.com/ai/forward-deployed-engineering/).

This is AWS’s stated operating model. Gartner’s 2026 warning is the buyer-side counterpart: without contractual IP, knowledge transfer, and exit, vendor FDE can become dependency. Source: [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-09-29-gartner-predicts-70-percent-of-enterprises-will-abandon-agentic-ai-built-by-vendor-forward-deployed-engineering-by-2028).

### Microsoft IP protection language

Covered in section 5. The public claim is that customer data, IP, and competitive advantage are not used to train models in ways that commoditize the customer. Sources: [Microsoft blog](https://blogs.microsoft.com/blog/2026/07/02/microsoft-frontier-company-ai-engineering-that-amplifies-and-protects-your-intelligence/), [Frontier Company](https://www.microsoft.com/en-us/frontier-company).

## 8. Practical constraints a researcher should document

Use this as a field checklist. Each item should be answered from the contract, the customer security review, or a primary public source, not from a generic FDE blog.

### Access and identity

- Named customer identity vs vendor identity vs shared account.
- MFA, SSO, and whether the FDE is in the customer directory.
- Least-privilege starting role; who approves elevation; whether elevation is time-bound.
- Whether agents and service accounts have their own identities.
- How accounts are disabled at rotation or exit.

### Data

- Data classes in scope: public, confidential, PII, PHI, PCI, CUI, classified, payment data, trade secrets.
- Whether prototypes may use production data, de-identified data, or only synthetic data.
- Who is allowed to approve extracts, and whether extracts may leave the customer environment.
- Whether prompts, logs, or eval sets can be sent to a vendor model endpoint.
- De-identification method, if used, and who attests that it meets the applicable legal standard.

### Environment

- Topology: vendor SaaS, customer VPC, private cloud, government region, on-premises, air gap.
- Approved remote path: VPN, VDI, jump host, or on-site only.
- Device rule: customer laptop, vendor laptop, or privileged workstation.
- Admin rights, USB, clipboard, and local storage of customer data.
- Whether the system needs an ATO, FedRAMP inheritance, IL authorization, or CMMC/NIST 800-171 evidence.

### Logging and operations

- What is logged, where logs live, and how long they are kept.
- Change windows, customer approval gates, and segregation of duties.
- Incident notice duties to the customer, and to regulators where the vendor is a business associate or processor.
- Handover artifacts: runbooks, architecture, access inventory, and named customer operators.

### Legal and commercial

- BAA, DPA, processor terms, and subprocessors.
- Data-residency and personnel-location commitments.
- IP: background IP, engagement deliverables, license vs assignment, and open-source use.
- Confidentiality, residual-knowledge language, and what field learning may enter the vendor product.
- Knowledge-transfer and exit plan, as Gartner and AWS both treat as part of a genuine FDE engagement.
- Screening: vendor background check, customer screening, citizenship, clearance, visitor badge.

### People and site

- Travel, on-site days, and escort rules.
- Training the customer requires before access: HIPAA, PCI, insider threat, classified briefing.
- What happens to notes, recordings, and local files when the engineer leaves.

## 9. What this pass could not verify

- No public source in this pass established a universal FDE rule that the engineer must use a customer laptop or a vendor laptop. Document the customer’s rule.
- The `public.cyber.mil` documents index still did not return usable text. The official DISA zip downloaded on this pass and contains CSP SRG V1R7, 30 June 2026. Use that document for IL5/IL6 teaching.
- FedRAMP process names changed in 2025–2026. Marketplace counts on FedRAMP.gov are a dated snapshot.
- DPDP Rules 6 and 15 were notified in November 2025 with delayed commencement. Do not treat them as fully in force on 30 December 2026 without re-checking.
- CMMC Phase II was suspended on 13 July 2026. The Department of War release and About CMMC page say NIST SP 800-171 Rev. 2 duties remain in force through self-assessments and select government-led assessments. DFARS 252.204-7012 remains in effect. The 60-day reform review announced on 13 July 2026 should be re-checked before teaching a later CMMC state.
- Microsoft and OpenAI IP and training statements are company commitments, not audited proof of every engagement.
- Gartner’s 70% abandonment prediction is an analyst forecast, not a measured outcome.
- This file does not inventory every country’s visitor, labor, or secrecy law. Defense contractor-accompanying-the-force rules are covered in [11-defense-government-and-dual-use.md](11-defense-government-and-dual-use.md).

## Research implication

Access, environment, device, logging, IP, and screening are delivery constraints, equal in rank to model quality. Later curriculum design should treat them as such. This file records the constraints. It does not design the module.
