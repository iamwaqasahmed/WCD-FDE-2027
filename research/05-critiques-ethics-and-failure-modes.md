# Critiques, ethics, and failure modes

A curriculum that only teaches the heroic version of FDE will produce graduates who cannot recognize a bad engagement.

## 1. Title inflation and FDE-washing

a16z’s Tom Hollands argues Palantir used “title arbitrage”: renaming undervalued integration work so high-agency engineers would take it. He also distinguishes genuine new work from empty renaming. Source: [Forward-deployed Job Titles](https://a16z.com/forward-deployed-job-titles/).

Gartner, 29 September 2026, said many providers now use “forward deployed” as a label for implementation, professional services, solution engineering, or AI consulting, and that some charge premium fees without delivery depth, program management, or change-management maturity. Gartner predicted that through 2028, less than 20% of FDE engagements will turn recurring customer needs into vendor core-product capabilities. Source: [Gartner press release](https://www.gartner.com/en/newsroom/press-releases/2026-09-29-gartner-predicts-70-percent-of-enterprises-will-abandon-agentic-ai-built-by-vendor-forward-deployed-engineering-by-2028).

Hacker News commenters in 2026 repeatedly say most FDEs at most companies are solutions architects by another name, and that “FDE-washing” is already underway. Sources: [HN thread on Orosz’s essay](https://news.ycombinator.com/item?id=48900432), [HN thread on FDE-washing](https://news.ycombinator.com/item?id=48373691). The same skepticism is older: 2014 and 2016 HN threads already asked whether FDE meant support, sales, or consulting. [HN 2014](https://news.ycombinator.com/item?id=8332583), [HN 2016](https://news.ycombinator.com/item?id=11647671).

Forbes in July 2026 quoted Anaplan CEO Charlie Gottdiener calling FDE a strong proof-of-concept sales motion that can leave customers paying FDEs “in perpetuity.” [Forbes](https://www.forbes.com/sites/stevebanker/2026/07/10/palantir-and-forward-deployed-engineering-what-should-we-believe/).

Ted Mabrey, former Palantir, wrote in 2024 that replicants copy the form and miss the function: they internalize systems-integration cost without the customer-alignment and product ambition that made Palantir’s FDE work. Source: [Sorry, that isn't an FDE](https://tedmabrey.substack.com/p/sorry-that-isnt-an-fde).

Shyam Sankar told Stratechery in October 2026 that many imitators are “jamming a sparkling form of sales engineering.” Barry McCardel uses the same phrase. Sources: [Stratechery](https://stratechery.com/2026/an-interview-with-palantir-cto-shyam-sankar-about-the-ai-religious-war/), [FDE culture](https://www.barry.ooo/posts/fde-culture). The longer adjacent-role and economics survey is in [15-adjacent-roles-gtm-and-economics.md](15-adjacent-roles-gtm-and-economics.md).

## 2. Consulting in a better logo

Critics argue the daily work is the old outsourcing and SI job: integrate systems, sit with stakeholders, file bugs upstream. Sources: [yetmike](https://yetmike.com/blog/forward-deployed-engineer-vs-outsourcing), [Rob Scott](https://www.robscott.tech/writing/the-fde-label-is-new), [KDnuggets](https://www.kdnuggets.com/forward-deployed-engineer-ais-hottest-new-career-or-consulting-with-a-better-title).

The strongest reply from defenders is not “this is not consulting.” It is: the vendor employs the implementer, the work is supposed to change the product, and the customer should be left able to operate the system. If those three conditions fail, the critique holds.

McKinsey’s October 2026 explainer is itself evidence of convergence: McKinsey partners say FDE and consultant roles are merging, and that leaving behind a working product is the distinction that still matters.

## 3. Buyer-side failure: dependency

Gartner predicts that by 2028, 70% of enterprises will abandon agentic AI built by vendor FDE, trapped by cost and unable to evolve the systems themselves. Gartner’s remedy is contractual and operational: use FDE only for problems that need deep product expertise; name an executive sponsor accountable for outcomes; specify IP, knowledge transfer, and exit; embed FDEs with internal experts; execute the exit plan.

AWS’s public FDE model is written against this failure: customers should move from observers to co-builders to autonomous operators.

A curriculum should teach both sides: how to run a vendor FDE engagement, and how to be the internal owner who prevents dependency.

## 4. Economics and gross margin

a16z’s Joe Schmidt argues AI startups should trade near-term margin for a moat, the way Salesforce, ServiceNow, and Workday did. Source: [Trading Margin for Moat](https://a16z.com/services-led-growth/).

The failure mode is the opposite: a services business with software-company costs, where every new customer needs another custom build. Ramp’s Leo Mehr calls the bad end state an “octopus”: a core product with a tentacle of spaghetti for each customer.

Nabeel Qureshi’s account of Palantir is the success case of the same bet: years of expensive field work, then Foundry and software margins. Copying the field motion without a productization path copies the cost without the payoff. MarketWatch’s April 2026 headline made the same point: copycats may not succeed. The fetched page was paywalled after the opening anecdote about Barry McCardel’s Palantir FDE years; the argument is widely summarized in secondary coverage.

Rocio Wu of F-Prime writes that if every deal needs bespoke engineering, “you don’t have a product; you have a consultancy with a logo,” and that if more than 30–40% of deployments need heavy FDE effort, the problem is product design. Forrester’s Ashutosh Sharma calls FDEs “training wheels” that work only if someone eventually takes them off. Sources: [F-Prime](https://www.fprimecapital.com/blog/the-uncomfortable-truth-about-fdes/), [Forrester](https://www.forrester.com/blogs/forward-deployed-engineers-are-the-training-wheels-for-ai-reinvention/).

## 5. Labor conditions and burnout

- Travel of 20–50% is standard; Anduril field roles can reach 80%; Palantir Echo roles can reach 75%.
- Barry McCardel, former Palantir FDE and Hex founder, told the WSJ the work means planes, ordinary hotels, and windowless conference rooms, and that customers often do not use what was built.
- Reddit threads on Palantir FDSE describe high autonomy, crunch, on-call, and mixed work-life balance. One 2017 commenter called it data integration plus SRE plus development; another called it traveling IT. Both views still appear in 2025–2026 threads.
- Practitioner essays in 2026 argue the role is staffed at near-100% utilization because it bills, which burns people and destroys the feedback loop.

WSJ’s March 2026 piece is titled “The Hottest Job in Tech Isn’t Very Glamorous.” Prestige has risen; the work has not become easy.

Non-U.S. coverage repeats the same labor critique. Les Echos quoted a Paris FDE on industrial-zone hotels and night coding. Computer Sweden compared FDEs to time-and-motion men who need the keys to the firm. No union was found that has organised specifically around FDEs. Sources: [Les Echos](https://www.lesechos.fr/tech-medias/intelligence-artificielle/ca-veut-dire-dormir-dans-des-hotels-de-zones-industrielles-etre-la-a-5-heures-du-matin-et-coder-en-plein-milieu-de-la-nuit-les-forward-deployed-engineers-la-nouvelle-lubie-des-start-up-dia-2243824), [Computer Sweden](https://computersweden.se/article/4171658/de-nya-tidsstudiemannen-vill-ha-nycklarna-till-ditt-foretag.html).

## 6. Prestige and identity

Software culture still treats product engineering as “real” engineering and customer work as support. Phillip Merrick and Lucas Mendes made this point to the WSJ. Palantir’s original title strategy was an attempt to reverse that status ranking. a16z’s 2026 essay says the strategy worked as a hiring moat.

Students need an honest preview: the job is high-status in 2026 hiring markets and still socially coded as field work inside many engineering cultures.

## 7. Ethics and contested customers

Palantir’s history is inseparable from intelligence, defense, policing, and immigration enforcement. Nabeel Qureshi’s essay is unusually direct about morally grey customers and about protests outside Palantir offices. France 24’s April 2026 coverage of Karp’s book and Palantir’s manifesto ties FDE hiring to a broader argument that Silicon Valley should serve Western defense. In 2018 Google employees asked the company to cancel Project Maven; Google later declined to renew it. In 2025 former Palantir employees published a letter saying founding principles had been violated. Sources: [Guardian Maven letter](https://www.theguardian.com/commentisfree/2018/apr/04/google-ceo-drones-ai-war-surveillance), [NPR on former Palantir workers](https://www.npr.org/2025/05/05/nx-s1-5387514/palantir-workers-letter-trump). The longer defense ethics survey is in [11-defense-government-and-dual-use.md](11-defense-government-and-dual-use.md).

A curriculum does not need to settle those debates. It does need to teach:

- Dual-use and customer selection as professional choices
- Data rights, surveillance risk, and civil-liberties constraints
- That “the customer” is not a single person; operators, executives, and the public can have conflicting interests
- Safety, evals, and human oversight when agents act in healthcare, finance, defense, or public services

Anthropic’s FDE posts explicitly frame the work as advancing safe, beneficial AI. Microsoft’s Frontier Company announcement emphasizes that customer IP must not be used to commoditize the customer. Those are employer claims. Students should learn to test them in architecture and contracts.

## 8. The MIT “95%” statistic

Many FDE explainers cite MIT NANDA’s July 2025 report, *The GenAI Divide*, for the claim that 95% of enterprise GenAI pilots fail or produce no return. The report itself calls the findings preliminary, based on 300+ public initiatives, 52 interviews, and 153 survey responses, and says figures are “directionally accurate” rather than official company reporting. A later claim-check notes that the 5% figure is a share of organizations reaching production, not a measured pilot-failure rate. Sources: [report PDF](https://assets-eu-01.kc-usercontent.com/7ff82934-dc53-0199-2df4-63cc0bc840bc/1c9155fa-b0bf-4d3b-b3d6-edaf626f3f78/v0.1_State_of_AI_in_Business_2025_Report.pdf), [Fortune coverage](https://fortune.com/2025/08/18/mit-report-95-percent-generative-ai-pilots-at-companies-failing-cfo/), [claim check](https://www.ai-first.company/evidence/claim-checks/mit-95-percent-of-ai-pilots-fail/).

Teach the deployment gap. Do not teach “95% of pilots fail” as a settled scientific fact.

## 9. Longevity risk

Christian & Timbers told TechCrunch the role might fade if agents automate deployment, and that demand may shift from enterprise AI to physical AI. The New Stack’s Matthew Burns asked whether enterprises will eventually bring the work in-house. OpenAI’s Jarvis says success means making FDEs unnecessary for a class of problem.

A curriculum should prepare people for a role that may change shape: more internal enterprise deployment, more partner-delivered FDE, more agent-assisted implementation, and possibly fewer heroic onsite heroics.

## 10. Academic framing of the title

Wikipedia cites a 2026 Academy of Management Review paper by Elizabeth H. Eley arguing that unconventional titles can be strategic projections of organizational identity rather than evidence of occupational novelty. Source cited by Wikipedia: Eley, “Vibe Managers, Gurus, and Rockstars,” *Academy of Management Review*, 15 September 2026, doi:10.5465/amr.2024.0311. This is a useful seminar reading: students should separate the work from the branding.
