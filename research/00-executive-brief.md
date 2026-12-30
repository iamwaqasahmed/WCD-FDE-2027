# Executive brief: forward deployed engineering as a curriculum subject

Research date: 30 December 2026.

## What the field is

A **forward deployed engineer** is a software engineer who works inside a customer’s environment, on the customer’s data and workflows, and is accountable for a production outcome rather than for a demo, a recommendation, or a ticket queue. Wikipedia’s current definition is close to the industry consensus: a customer-facing software engineer who implements a vendor’s product inside a client company, often alongside the client’s employees for a defined period. The phrase “forward-deployed” is borrowed from U.S. military usage. See [Wikipedia: Forward deployed engineer](https://en.wikipedia.org/wiki/Forward_Deployed_Engineer).

The role was popularized by Palantir. Palantir’s own 2019 engineering post is still the cleanest internal definition: product engineers (“Devs”) build “one capability, many customers”; forward deployed software engineers (“Deltas”) deliver “one customer, many capabilities.” Deltas sit in Business Development and measure success by impact on the customer’s goal. Source: [Dev versus Delta](https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87).

The genuine FDE model has a second half that many 2025–2026 imitators skip: field work is supposed to feed the product. Bob McGrew’s metaphor, repeated across practitioner writing, is that the FDE builds a **gravel road** for one customer and the product team paves it into a highway for the next customers. Source: [YC talk with Bob McGrew](https://www.youtube.com/watch?v=Zyw-YA0k3xo).

## Why the role exploded in 2025–2026

Enterprise AI created a deployment gap. Models can demo well and still fail inside messy data, undocumented workflows, identity systems, and regulated processes. OpenAI’s Colin Jarvis calls this “the deployment gap” and says the FDE team’s job is to make itself obsolete by raising the floor for the next customer. Source: [What FDE means at OpenAI](https://openai.com/index/forward-deployed-engineering-means/), 22 October 2026.

Several independent labor-market signals point the same direction, even though the percentages differ because they measure different things:

- Indeed postings more than 10× in 2025 vs 2024, per the Wall Street Journal, 12 March 2026.
- Indeed postings about 729% year over year by April 2026, per Business Insider, 16 May 2026.
- Lightcast: “forward-deployed” postings up more than 1,000% January–August 2026 vs the same period in 2025, and more than 4,600% vs 2023, per Fortune, 3 September 2026.
- Lenny Rachitsky / TrueUp: open FDE roles up 4.6× in a year to about 1,500 globally, while overall engineering openings grew 2.5%. He notes some of the jump is retitling of sales-engineer work.
- LinkedIn, as reported by Reuters in February 2026: demand for FDE and similar roles grew 42-fold from 2023 to 2025, with only about 9,000 such roles created globally.

Capital followed the talent gap. In 2026:

- OpenAI launched the OpenAI Deployment Company on 11 May 2026, with more than $4 billion of initial investment and an agreement to acquire Tomoro (~150 FDEs and deployment specialists). [OpenAI announcement](https://openai.com/index/openai-launches-the-deployment-company/)
- Anthropic and investors launched **Ode with Anthropic**, an implementation firm built around Fractional AI. [TechCrunch, 15 July 2026](https://techcrunch.com/2026/07/15/anthropic-blackstone-bet-the-next-trillion-dollar-ai-business-is-implementation-not-models/)
- AWS committed $1 billion to an FDE organization on 30 June 2026. [AWS](https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers)
- Microsoft announced Microsoft Frontier Company on 2 July 2026: $2.5 billion and 6,000 industry and engineering experts, explicitly saying the effort “goes beyond” the FDE label. [Microsoft](https://blogs.microsoft.com/blog/2026/07/02/microsoft-frontier-company-ai-engineering-that-amplifies-and-protects-your-intelligence/)
- Google Cloud expanded FDE hiring in May 2026. [Channel Dive](https://www.channeldive.com/news/google-cloud-forward-deployed-engineering-jobs/820176/)
- Anthropic launched Claude Frontier Academy on 2 October 2026, a $100 million program aiming to train 10,000 “Frontier Deployed Engineers” by the end of 2027. [Anthropic](https://www.anthropic.com/news/claude-frontier-academy)

## What a curriculum has to teach

Job posts and practitioner accounts converge on a hybrid skill stack. Technical depth is necessary and not sufficient.

1. **Software engineering fundamentals.** Production Python and usually TypeScript; APIs; debugging unfamiliar systems; cloud, containers, identity.
2. **Data integration.** Access negotiation, messy formats, pipelines, permissions, audit. This is the Palantir core, described by Nabeel Qureshi and Sarah Constantin.
3. **Applied AI systems.** RAG, agents, tool use, MCP, evals, observability, cost and latency, human review. Snowflake, Anthropic, Cohere, Scale AI, and Google Cloud posts all require this.
4. **Discovery and scoping.** Interviewing users, mapping workflows, separating observations from assumptions, saying no. Ramp’s mantra is “always be scoping.”
5. **Delivery under ambiguity.** Decomposition, trade-offs, production rollout, handover, runbooks.
6. **Communication and stakeholder work.** Writing, executive explanation, low ego, travel, and political navigation inside someone else’s organization.
7. **Product judgment and generalization.** Deciding what to hack for one customer and what to turn into a reusable pattern.
8. **Security, governance, and ethics.** Especially for defense, healthcare, finance, and government deployments.
9. **Handover and customer self-sufficiency.** AWS and Gartner both treat exit and knowledge transfer as part of the job, not an afterthought.

## What the curriculum should not do

- Treat every posting titled FDE as the same job. Vinoo Ganesh, Ted Mabrey, Gergely Orosz, and Hacker News commenters all document title drift: some “FDEs” are sales engineers, some are consultants, some are genuine embedded builders.
- Teach Palantir’s model as the only legitimate form. Defense field engineering at Anduril, billable professional-services FDE at Databricks, and research-aligned FDE at OpenAI are different operating models.
- Ignore the critiques. Gartner predicted on 29 September 2026 that 70% of enterprises will abandon vendor-built agentic AI delivered by FDE by 2028, and warned of “FDE washing.” Practitioners report travel, burnout, and prestige problems.
- Rely on 2026 SEO course sites as primary sources. Several 12-week “FDE curricula” appeared in 2026. They are useful as market signals. Primary sources remain company writing, job posts, and practitioner accounts.

## Curriculum implication in one sentence

Train engineers who can enter an unfamiliar organization, find the real workflow, ship a production system on the customer’s stack, measure whether it works, leave the customer able to run it, and send the reusable lesson back to a product team.
