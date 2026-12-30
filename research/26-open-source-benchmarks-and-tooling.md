# Open-source benchmarks, playbooks, and tooling

Snapshot: 30 December 2026. This file inventories public artifacts that use the FDE name. It does not treat those artifacts as one object.

Keep six classes separate:

1. **Human occupation.** Palantir’s Forward Deployed Engineering method, OpenAI and Anthropic field writing, and employer job posts.
2. **Agent-delivery benchmarks.** Papers and harnesses that score models or scaffolds on delivery-like tasks.
3. **Palantir AI FDE.** A Foundry agent product named after the role.
4. **Eval and observability tools.** General LLM platforms named in some FDE posts.
5. **Developer cookbooks.** OpenAI and Anthropic recipes for building and hosting agents.
6. **Secondary GitHub handbooks and interview-prep repos.** Career and teaching artifacts. Star count is not evidence quality.

GitHub HTML pages rendered 0 stars even for large repos on this date. Star counts below are GitHub REST API `stargazers_count` on 30 December 2026.

## Agent-delivery benchmarks

These papers use FDE language because they seat an agent in a delivery role. They do not measure the labor market, pay, or human FDE practice.

### Baidu FDE-Bench: underspecified customer delivery

Paper: [arXiv:2610.14539v4](https://arxiv.org/abs/2610.14539), 24 December 2026. Authors: Huaiming Li and colleagues, Famou Agent Team, Baidu AI Cloud, with university coauthors. Project page: [baidubce.github.io/FM-Agent/FDE-Bench](https://baidubce.github.io/FM-Agent/FDE-Bench/). Code: [baidubce/FM-Agent](https://github.com/baidubce/FM-Agent), 153 stars. Harness lives under `FDE-Bench/`. Data release: [fde-bench-v0.1.0](https://github.com/baidubce/FM-Agent/releases/tag/fde-bench-v0.1.0), published 19 December 2026. The release notes say that data mirrors `sponyo531/fde-bench@v0.1.0`.

What it measures: 49 de-identified customer projects, 29 combinatorial optimization and 20 machine learning, with 266 clarification targets. Agents talk to a simulated customer, then submit artifacts scored against a customer-accepted FDE reference of 1.0. Highest mean Quality **0.5510** (Codex + GPT-6-Astra). Highest delivery success rate **6.12%** (OpenHands + Qwen3.8-Max). Those two peaks come from different systems. The project page also reports 8 of 49 cases with any reference-level run across 18 configurations.

Licenses, from [LICENSE_STATUS.md](https://github.com/baidubce/FM-Agent/blob/main/FDE-Bench/LICENSE_STATUS.md): harness MIT; case data CC BY-NC-ND 4.0.

Limits stated by the authors: coverage is optimization and ML only; the simulated customer does not change requirements mid-run; original discussion transcripts are not released. The paper’s “first benchmark built from real customer projects” line is the authors’ claim.

**Case 040 disagreement.** Official [DATA.md](https://github.com/baidubce/FM-Agent/blob/main/FDE-Bench/DATA.md) says `040_frailty_cohort_analysis` uses a small synthetic cohort tracked in Git, and that all 49 cases have complete data. The live instruction file describes 合成数据. The earlier mirror [sponyo531/fde-bench DATA.md](https://github.com/sponyo531/fde-bench/blob/main/DATA.md) still says HRS files for case 040 are withheld and that public data cover 48 cases. Teach the disagreement. Prefer the official FM-Agent tree for the current release. The mirror repo has 2 stars and is not a GitHub fork.

**ICLR 2027 status disagreement.** arXiv v4, the project page, and the FM-Agent README say “Accepted at ICLR 2027.” Live OpenReview HTML stayed behind a browser check on 30 December 2026: forum `ve6kfpCq6U` redirected to “Verifying your browser.” The public OpenReview search API, reopened the same day, labels the paper “ICLR 2027 Conference Submission,” venueid `ICLR.cc/2027/Conference/Submission`, forum `ve6kfpCq6U`, number 39301, bibtex note “under review,” and `mdate` 27 December 2026. [potentialpaper](https://potentialpaper.com/s/47574) still reports Program Chairs Accept on 17 December 2026 and a poster recommendation. [acceptodds](https://acceptodds.com/papers/iclr2027-39301), reopened the same day, headlines “Under review as a conference paper at ICLR 2027,” while still showing the reviews, rebuttal, and area-chair poster recommendation. Teach the disagreement. Do not treat a mirror headline as OpenReview.

An earlier anonymous review mirror, [anonymous.4open.science/r/FDE-Bench](https://anonymous.4open.science/r/FDE-Bench/), still opened on this date and still describes 49 cases.

### Ding et al. FDE-Bench: deployment-environment configuration

Paper: [arXiv:2609.27571](https://arxiv.org/abs/2609.27571), submitted 23 September 2026. Authors: Weihang Ding, Junfei Zhan, Yueting Li, Qirong Guo. Project page: [charlesdingd.github.io/fde-bench](https://charlesdingd.github.io/fde-bench/). The project page places the work at the NeurIPS 2026 Workshop on Agentic AI Benchmarks and Applications for Enterprise Tasks.

What it measures: 136 Docker, Compose, and Kubernetes tasks, greenfield and repair. Agents submit declarative artifacts. The live environment is destroyed, the files are re-applied, and programmatic checks run. No LLM judge. Resolved means a perfect replay score.

**Number disagreement.** arXiv v1, dated 23 September 2026: seven models resolve **52.9–75.0%**; the best resolves 75%; one practicing engineer directing Claude-Sonnet-5 resolves 92% against **72%** for the autonomous baseline on a 25-task subset. The live arXiv HTML, still labeled v1 on 30 December 2026, uses equal layer weights of 0.25 and the score lattice `{0, 0.25, 0.50, 0.75, 1.00}`. It says original scores used 0.20/0.25/0.35/0.20 and remain archived. The HTML human case study prints 23 of 25 against 18 for the autonomous episodes, and 17 on the frozen grid. Project page: **77.3%** best agent; the same human case study prints **68** for the autonomous baseline; repair 80.2% and greenfield 52.1% on a 133-task grid; layer weights still print L1 +20 / L2 +25 / L3 +35 / L4 +20; scores land only on `0 · 20 · 45 · 65 · 80 · 100`; the page also prints `s = 0.20b + 0.25br + 0.35bre + 0.20brc`. Do not merge those figures.

Code: the arXiv HTML cites [anonymous.4open.science/r/fde-bench-dev-B471](https://anonymous.4open.science/r/fde-bench-dev-B471/). On 30 December 2026 WebFetch returned 403. A browser opened the anonymous page, listed the file tree, and the README body printed “GitHub access needs attention” and “Anonymous GitHub cannot access the source repository on GitHub.” The files listing API had returned 200 earlier the same day; the repo metadata endpoint returned 401. No public GitHub repo for this benchmark appeared under [github.com/Charlesdingd](https://github.com/Charlesdingd). The project page says a score does not certify production security, live-traffic behavior, or cloud IaC.

This is a different object from Baidu FDE-Bench. Do not combine the scores.

### Community FDE-Bench v2

[SangbumChoi/FDE-Bench-v2](https://github.com/SangbumChoi/FDE-Bench-v2), 0 stars. Site: [sangbumchoi.github.io/FDE-Bench-v2](https://sangbumchoi.github.io/FDE-Bench-v2/). README: independent benchmark across customer languages, company policies, and difficulty; claims no dependency on any other benchmark’s code or data. The live site listed 13 built cases. No paper was found in this pass.

### FDE-Gym

Paper: [arXiv:2610.22350](https://arxiv.org/abs/2610.22350), submitted 15 October 2026. Site: [fde-gym.com](https://fde-gym.com/). Harness: [deeplethe/fde-gym](https://github.com/deeplethe/fde-gym), 90 stars, Apache-2.0, last updated 23 December 2026. Data: [DeepLethe/FDE-Gym](https://huggingface.co/datasets/DeepLethe/FDE-Gym), Hugging Face `gated=manual`, 44 likes, 564 downloads, lastModified 16 October 2026. Examples: [DeepLethe/FDE-Gym-examples](https://huggingface.co/datasets/DeepLethe/FDE-Gym-examples), ungated, CC BY-NC 4.0, 5 likes.

What it measures: 95 tasks from 20 scenarios and 18 sectors. Agents enter a simulated customer environment, ask scripted stakeholders, and ship a system scored on held-out traffic. Best configuration mean score **0.56**; **14 of 95** tasks resolved, defined as score ≥ 0.8 with no incident. The live site leaderboard, reopened 30 December 2026, prints opus-5.5 at **0.563**. The paper says **no human baseline yet**. 75 variants and all reference solutions are held out. The 20 original tasks are available on request. Cases are adapted from real deliveries, then rebuilt as simulated environments.

Dual use: the GitHub README presents FDE Gym as an online judge that people work with a coding agent. The paper evaluates models.

### Related paper with a different name

[Ding and Zhan, EMNLP 2026 Industry](https://aclanthology.org/2026.emnlp-industry.52/), DOI [10.18653/2026.emnlp-industry.52](https://doi.org/10.18653/2026.emnlp-industry.52). Title: *Trains but Doesn’t Learn*. Post-training delivery benchmark for agents in an FDE seat. The opened ACL page does not use the FDE-Bench name. Keep it separate from both FDE-Bench papers. Also [arXiv:2609.25237](https://arxiv.org/abs/2609.25237).

GitHub name search for `fde-bench` also returns unrelated finite-difference, course, and take-home repos. Those are not FDE sources.

## Palantir: human method and AI FDE product

**Human method.** [Architecture Center overview](https://www.palantir.com/docs/foundry/architecture-center): platforms are developed through Forward Deployed Engineering, “the human equivalent of backpropagation.” [AIP, Foundry, and Apollo](https://www.palantir.com/docs/foundry/architecture-center/platforms): same phrase, plus embedded engineers “from war zones to factory floors.”

**Product.** [AI FDE overview](https://www.palantir.com/docs/foundry/ai-fde/overview): “AI Forward Deployed Engineer (AI FDE) is an interactive agent that operates Foundry.” Requires AIP. [Best practices](https://www.palantir.com/docs/foundry/ai-fde/best-practices): verify generated resources; track function performance with AIP Evals. Page wording: “AI FDE can execute operations in rapid succession, with only seconds between each action.” [AIP Evals](https://www.palantir.com/docs/foundry/aip-evals) is also available inside AI FDE. [November 2025 announcements](https://www.palantir.com/docs/foundry/announcements/2025-11): AI FDE beta from the week of 17 November 2025. [March 2026 announcements](https://www.palantir.com/docs/foundry/announcements/2026-03): AI FDE generally available, dated 12 March 2026.

`https://www.palantir.com/docs/foundry/fdse` redirected to the Palantir docs 404 page on 30 December 2026. Role write-ups remain on Palantir blogs and job posts.

## Eval tools named in FDE posts

These are general LLM and agent eval platforms. The FDE link is that some human FDE posts name them.

Live Snowflake posts, 30 December 2026:

- [Frontier FDE, REQ21507](https://careers.snowflake.com/us/en/job/SNCOUSB9B411187DE248CE92CCD15F7CC20546EXTERNALENUSA276EB40644B43849D9ABAE1C263BAA6/Forward-Deployed-Engineer-Frontier-Engineering) is an India seat: Bengaluru and Mumbai on the India careers list and Ashby. [Sydney Frontier FDE](https://jobs.ashbyhq.com/snowflake/d5717e58-41aa-4e77-9385-721de688df9e) is a separate Sydney post. Both prefer “eval and observability tooling (e.g., Braintrust, LangSmith, Arize, Weave, Promptfoo).”
- [Senior FDE, Applied AI, ASHREQ-8547](https://careers.snowflake.com/us/en/job/SNCOUS12E8A44482BF410FB8FDAB1CC02F05F4EXTERNALENUSFE41FD7E56AD4BDCB13F20ADB2542171/Senior-Forward-Deployed-Engineer-Applied-AI): same five tools; **7+ years**; base $200,000–$287,500.
- [Senior FDE, Frontier Engineering – Applied AI, ASHREQ-6764](https://careers.snowflake.com/us/en/job/SNCOUSA253CD7A2E69453EB8B604BE3E91B6C2EXTERNALENUS12455179F3FF4739B8C0C21F3C116B87/Senior-Forward-Deployed-Engineer-Frontier-Engineering-Applied-AI): **8+ years**. Careers prints $200,000–$287,500. The [Ashby page](https://jobs.ashbyhq.com/snowflake/12455179-f3ff-4739-b8c0-c21f3c116b87) for the same req prints $200K–$270K. This post does not name the five tools. A separate Frontier Engineering URL, `SNCOUSB010D8856B5B4174A433EF938083FD31…`, returned 404 on 30 December 2026.
- [Senior FDE AI/ML](https://jobs.ashbyhq.com/snowflake/2cdae7d2-7886-4739-b9fe-3b3565ba65d1): **5+ years**; preferred Braintrust, LangSmith, Arize, MLflow, Kubeflow, Airflow, Docker, Kubernetes. Weave and Promptfoo are not on this list.

Secondary post: [Hire Overseas FDE PCS919](https://apply.workable.com/j/DF81651861) lists LangSmith, Langfuse, or promptfoo as nice-to-have.

| Tool | Docs opened | GitHub, 30 Dec 2026 | Caveat |
| --- | --- | --- | --- |
| Braintrust | [braintrust.dev/docs](https://www.braintrust.dev/docs) | [autoevals](https://github.com/braintrustdata/autoevals) 1,111 stars; [JS SDK](https://github.com/braintrustdata/braintrust-sdk-javascript) 34 | Hosted product. |
| LangSmith | [docs.smith.langchain.com](https://docs.smith.langchain.com/) | [langsmith-python](https://github.com/langchain-ai/langsmith-python) 42; [langsmith-javascript](https://github.com/langchain-ai/langsmith-javascript) 24 | [langsmith-sdk](https://github.com/langchain-ai/langsmith-sdk) archived 16 Oct 2026. LangChain hires **Deployed Engineer**, not FDE: [Seattle posting](https://jobs.ashbyhq.com/LangChain/60d3bd4f-e80f-45fb-9801-725d8b681d54), 5+ years, $165,000–$380,000, travel % not stated. The [Early Career SF post](https://jobs.ashbyhq.com/LangChain/0f35c8e1-9318-411d-929b-04c60e6d8522) asks 1–3 years and 40% travel. |
| Arize / Phoenix | [arize.com/docs/phoenix](https://arize.com/docs/phoenix) | [Arize-ai/phoenix](https://github.com/Arize-ai/phoenix) 12,892 | Phoenix docs: Elastic License 2.0. Managed product is Arize AX. |
| Weave | [weave-docs.wandb.ai](https://weave-docs.wandb.ai/) | [wandb/weave](https://github.com/wandb/weave) 1,161 | Docs last modified 20 Nov 2026. Docs say CoreWeave Agent Lens is the successor; both still receive tracing data. |
| Promptfoo | [promptfoo.dev/docs/intro](https://www.promptfoo.dev/docs/intro/) | [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) 29,051 | MIT CLI/library. REST recheck later on 30 Dec 2026. |

Eval-vendor FDE jobs, occupation evidence:

- [Braintrust FDE, San Francisco](https://www.braintrust.dev/careers/2fd567c7-e7b6-411e-a9e5-0dbbb70c7bb0): post-sales; 4+ years customer-facing.
- [Arize Forward Deployed Engineer, APJ](https://arize.com/role/?gh_jid=5993317004): Singapore area; 2–5 years software development. The official [Greenhouse board](https://boards.greenhouse.io/arizeai), reopened 30 December 2026, listed only this FDE title. U.S. “Forward Deployed AI Engineer” titles appeared on LinkedIn and other aggregators; they were not on the employer board.

CoreWeave’s careers list, reopened 30 December 2026, names **Senior Forward Deployed Engineer, AI Agents** in San Francisco / Sunnyvale, plus **Senior Software Engineer II, Inference – Support / FDE** and **Senior Software Engineer I, Inference – Support / FDE**, both Bellevue / Sunnyvale. The job URLs `gh_jid=4703200006` and `gh_jid=4735211006` still rendered as the generic openings shell in automated fetch and in a browser, so the posting bodies were not confirmed on those official job pages.

## Cookbooks versus field playbooks

OpenAI cookbook: [openai/openai-cookbook](https://github.com/openai/openai-cookbook), 78,852 stars, MIT. REST recheck later on 30 December 2026. Closest eval recipe opened: [Eval Driven System Design](https://developers.openai.com/cookbook/examples/partners/eval_driven_system_design/receipt_inspection), 2 June 2025, marked archived and read-only. The live page does not use the FDE title. Human-occupation OpenAI pages remain [What FDE means at OpenAI](https://openai.com/index/forward-deployed-engineering-means/) and the [FDE business page](https://openai.com/business/forward-deployed-engineering/).

Anthropic cookbooks: [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks), 57,039 stars, MIT. [Hosting your agent](https://platform.claude.com/cookbook/claude-agent-sdk-07-hosting-the-agent) covers Docker, Modal, and Kubernetes. The opened page does not mention FDE.

Human FDE playbooks live outside the cookbooks. [Notes from the Field](https://claude.com/resources/collections/notes-from-the-field): “Anthropic's forward deployed engineers share best practices from real customer deployments.” The agent-playbook article is dated 7 December 2026 in secondary coverage; the collection card prints 14 December 2026. Teach the dating. [Agent playbook](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents), [Infrastructure](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build).

GitHub code search for “forward deployed” inside the two cookbook repos returned 401 without authentication. The conclusion that cookbooks are not FDE manuals rests on the opened recipe pages and on the first-party field notes, not on a complete unauthenticated code search.

## Secondary GitHub handbooks and interview prep

These teach or describe the human job. They are not primary evidence of what FDE work is.

| Repo | Stars | Label |
| --- | --- | --- |
| [xdash/FDE-the-Guidance-Book-of-Forward-Deployed-Engineer](https://github.com/xdash/FDE-the-Guidance-Book-of-Forward-Deployed-Engineer) | 5,975 | Secondary Chinese handbook. Print ISBN already in file 10. |
| [RichardXu001/the-fde-handbook](https://github.com/RichardXu001/the-fde-handbook) | 160 | Secondary handbook. Default branch `master`. GitHub HTML still rendered 0 stars. |
| [yeasy/forward_deployed_engineering_guide](https://github.com/yeasy/forward_deployed_engineering_guide) | 70 | Secondary handbook |
| [goday-org/FDE-Handbook](https://github.com/goday-org/FDE-Handbook) | 64 | Secondary bilingual handbook |
| [fdeopen/awesome-fde](https://github.com/fdeopen/awesome-fde) | 33 | Secondary index |
| [iarsingh/fde-engagement-playbook](https://github.com/iarsingh/fde-engagement-playbook) | 1 | Secondary playbook |
| [Unireverse-ai/fde-playbook](https://github.com/Unireverse-ai/fde-playbook) | 0 | Secondary / vendor method |
| [weissmanntobi-del/genai-forward-deployed-engineer-playbook](https://github.com/weissmanntobi-del/genai-forward-deployed-engineer-playbook) | 0 | Unofficial Google Cloud prep; README says not affiliated with Google |
| [Asresh/fde-curriculum](https://github.com/Asresh/fde-curriculum) | 1 | Secondary field guide |
| [global-fde/awesome-fde-resources](https://github.com/global-fde/awesome-fde-resources) | 397 | Secondary index |
| [libaice/Awesome-FDE](https://github.com/libaice/Awesome-FDE) | 136 | Secondary index |
| [amitshekhariitbhu/forward-deployed-engineer-roadmap](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap) | 1,973 | Career roadmap. REST recheck 30 Dec 2026. |
| [pierpaolo28/Awesome-FDE-Roadmap](https://github.com/pierpaolo28/Awesome-FDE-Roadmap) | 1,872 | Career roadmap. Repo title uses “Forward Deployment Engineer.” |
| [VanGong1999/FDE](https://github.com/VanGong1999/FDE) | 591 | Secondary Chinese knowledge base |

Interview-prep, also secondary:

| Repo | Stars | Note from opened README or API |
| --- | --- | --- |
| [priyankavergadia/fde-cookbook](https://github.com/priyankavergadia/fde-cookbook) | 497 | Mixes practice and interview prep |
| [lilyanAhmetoglu/fde-interview-handbook](https://github.com/lilyanAhmetoglu/fde-interview-handbook) | 88 | README: text written by Claude; customers and numbers in cases invented; about 4 of 10 reported questions from candidates |
| [dataPro-lgtm/fde-interview-fieldbook](https://github.com/dataPro-lgtm/fde-interview-fieldbook) | 59 | Claims source-backed cases. Not independently audited here. |
| [ajitesh123/fde-interview-handbook](https://github.com/ajitesh123/fde-interview-handbook) | 0 | Practice questions and company loops |
| [Sourav692/Forward-Deployed-Engineer-Interview-Prep](https://github.com/Sourav692/Forward-Deployed-Engineer-Interview-Prep) | 2 | Self-contained interview course |
| [adityatandon15/Forward-Deployed-Engineer-Full-Course](https://github.com/adityatandon15/Forward-Deployed-Engineer-Full-Course) | 261 | Course notes and code |
| [Subh24ai/FDE-handbook](https://github.com/Subh24ai/FDE-handbook) | 0 | 52-chapter handbook including interview paths |

First-party playbooks remain Palantir docs, OpenAI FDE posts, and Anthropic Notes from the Field.

## What not to collapse

- A high agent-benchmark score is not evidence that a person can do the FDE job.
- Palantir AI FDE is software. Palantir Forward Deployed Engineering is a human method.
- Braintrust, LangSmith, Arize, Weave, and Promptfoo are eval tools. They are not FDE benchmarks.
- Three public objects now use an FDE-Bench name: Baidu delivery, Ding configuration, and community v2.
- Interview-prep GitHub repos are hiring-market artifacts.
