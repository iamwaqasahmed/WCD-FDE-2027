# Compensation source triangulation

Snapshot date: 30 December 2026. This file extends [04-labor-market-and-compensation.md](04-labor-market-and-compensation.md). Pay series measure different things. Do not average them.

## How to read a figure

| Kind of number | What it usually is | What it is not |
| --- | --- | --- |
| Posted range | Advertised base, sometimes OTE | Realized total compensation |
| Levels.fyi / Blind | Self-reported total compensation | A census or a government wage |
| Glassdoor | Modeled estimate from user reports plus other data | A live median of current offers |
| Indeed / Lightcast / Revelio / LinkedIn listed pay | Posting or listed salary | Total compensation |
| H-1B LCA offered wage | Offered base on a certified filing | A hire, or equity |
| BLS / ONS / Job Bank / MOM | Adjacent software-occupation wages | An FDE wage series |
| GSA CALC ceiling | Not-to-exceed hourly rate on a schedule | A wage paid, or Palantir’s internal FDE pay |

## United States aggregators, re-checked 30 December 2026

| Source | Figure | Sample / date | Caveat |
| --- | --- | --- | --- |
| Levels.fyi HTML and markdown | Median U.S. FDE total compensation **$230,000** | **182** salaries; updated 30 Dec 2026 | Self-reported TC. [HTML](https://www.levels.fyi/t/software-engineer/title/forward-deployed-engineer), [markdown](https://www.levels.fyi/t/software-engineer/title/forward-deployed-engineer.md) |
| Levels.fyi FAQ, same HTML page | “Paid the most in the United States” **$320,000** | Same page | Internally inconsistent with the $230,000 headline. The same page lists Virtual Reality Software Engineer at $320,000. Prefer the dated headline. |
| Glassdoor U.S. | FAQ average **US$140,616**; typical range **US$107,076–US$186,740**; base **US$84K–US$143K**; additional **US$23K–US$43K** | **702** salaries; FAQ as of Dec 2026 | Modeled estimate. Browser reopen later on 30 Dec 2026 printed FAQ average US$140,616. Earlier corpus text rounded that to $141,000. Prefer the printed FAQ figure. The same reopen redirected to glassdoor.ca; Location still said United States. The recent-salaries module on that render listed Canada rows, latest Toronto **22 Dec 2026**. U.S. recent-submission dates were not visible on that render. [Glassdoor](https://www.glassdoor.com/Salaries/us-forward-deployed-engineer-salary-SRCH_IL.0,2_IN1_KO3,28.htm) |
| Indeed U.S. | Average base **$177,405**; **$114,535–$274,783** | **3.5k** posting salaries; updated **21 Dec 2026** | Posted/estimated base, past 36 months. [Indeed](https://www.indeed.com/career/forward-deployed-engineer/salaries) |
| LinkedIn Salary Insights | No public FDE salary page | Checked 30 Dec 2026 | Standalone Salary Explorer URLs returned 404. |
| LinkedIn Economic Graph, via CNBC | Median listed **$199,000**; 2026 median low–high **~$150k–$220k** | Study Aug 2026; CNBC 18 Aug 2026 | PDF methodology: listed base-salary midpoint on U.S. postings. A later 30 Dec 2026 PDF extract recovered the 2026 chart table: Forward deployed median low–high **~$150k–$220k**, median midpoint **$199k**, p25–p75 **~$170k–$220k**, p05–p95 **~$140k–$260k**. Appendix A.1 prints 2023 and 2024 median midpoint **~$150,000**. The education scatter prints **$195,000**. Chart-derived. FDE pay *n* is still not printed. |
| Lightcast via CNBC | Median advertised **$195,456** | Jan–Sep 2026 | Advertised salary. |
| Revelio Labs | Average listed U.S. FDE salary **$193,000** since 2025 | Published 22 Dec 2026; updated 28 Dec 2026 | Listed posting salary. |
| Comprehensive.io | Median disclosed range **$153,950–$211,728**; mid **$182,839** | Headline: **770** postings, **156** companies. Same page also says **141** data points | Advertised ranges. Country is not printed. [Comprehensive](https://app.comprehensive.io/benchmarking/postings?title=Forward+Deployed+Engineer) |
| Pave, 6 Aug 2026 | FDE is now a benchmarked job family. No public dollar median. | Customer HRIS | August release page does not print a median. [Pave](https://www.pave.com/blog-posts/august-market-data-release-forward-deployed-engineering) |
| Pave, 7 Nov 2025 preview | **−9.2%** vs SWE Generalist; **+23.7%** vs Customer Support Engineering; **+16.2%** vs TAM | ~9,000 customers; 1.24% of companies had an FDE title as of Sep 2025 | Preview, before FDE was a catalog job. [Pave](https://www.pave.com/blog-posts/forward-deployed-engineer-on-the-rise) |
| Pave CEO LinkedIn, 28 Aug 2026 | U.S. Tier-1 IC base about **93–106%** of SWE generalist | Commentary on Pave data | Not printed on the August release page. [Schulman](https://www.linkedin.com/posts/matt-schulman-15911861_%F0%9D%97%9B%F0%9D%97%BC%F0%9D%98%84-%F0%9D%97%BA%F0%9D%98%82%F0%9D%97%B0%F0%9D%97%B5-%F0%9D%98%80%F0%9D%97%B5%F0%9D%97%BC%F0%9D%98%82%F0%9D%97%B9%F0%9D%97%B1-%F0%9D%98%86%F0%9D%97%BC%F0%9D%98%82-%F0%9D%97%BD%F0%9D%97%AE%F0%9D%98%86-activity-7499122421153583104-NdtC) |
| Pave, Josh Steinfeld LinkedIn, 13 Aug 2026 | IC FDE pay within **5%** of SWE at most levels; **6%** premium at P6 | Tier-1 cities | Same caveat. [Steinfeld](https://www.linkedin.com/posts/josh-steinfeld_%F0%9D%97%97%F0%9D%97%BC-%F0%9D%97%9C-%F0%9D%97%BB%F0%9D%97%B2%F0%9D%97%B2%F0%9D%97%B1-%F0%9D%98%81%F0%9D%97%BC-%F0%9D%97%BD%F0%9D%97%AE%F0%9D%98%86-%F0%9D%97%99%F0%9D%97%BC%F0%9D%97%BF%F0%9D%98%84%F0%9D%97%AE%F0%9D%97%BF-activity-7493712991776030721-fyZz) |
| Blind | No FDE-title median found | — | Palantir company page is all titles, not FDE. Anecdotal offers are not a market median. |

## H-1B LCA offered wages

FDE titles appear in Labor Condition Application disclosure data. An LCA is not a hire. Wages are offered **base**, usually the lower bound of a filed range. Primary DOL `.xlsx` files on the [OFLC performance page](https://www.dol.gov/agencies/eta/foreign-labor/performance) returned **403** to automated download on 30 Dec 2026. Figures below are from sites that index those DOL files. Extracts disagree because title match, fiscal window, and certified-only filters differ.

| Extract | Figure | Sample | Window |
| --- | --- | --- | --- |
| [h1bdata.info, 2026](https://h1bdata.info/index.php?em=&job=forward+deployed+engineer&city=&year=2026) | Median **$161,637** | **155** records | Year 2026; index through Sep 2026 |
| [h1bdata.info, all years](https://h1bdata.info/index.php?em=&job=Forward+Deployed+Engineer&city=&year=All+Years) | Median **$155,000** | **351** records | 2014–2026 |
| [h1bwagelookup](https://h1bwagelookup.com/title/forward-deployed-engineer) | FY2026 certified median **$160,000**; 25th–75th **$145,000–$185,000** | FY2026 Q1–Q3: **124**; reporting window total **168** | Data through 30 Jun 2026 |
| [h1blookup](https://h1blookup.com/job/forward-deployed-engineer/) | Median **$160,000**; middle 50% **$143,000–$185,000** | **227** certified LCAs, **87** employers | FY2022–FY2026 |
| [WageCheck](https://h1b.checkapi.co/title/forward-deployed-engineer) | Median offered **$155,000**; middle half **$140,000–$185,000** | **130** certified LCAs, **54** employers | DOL data of 30 Sep 2026 |

Palantir is the largest sponsor in the lookup tables, with median offered base around **$145,000**. WageCheck says most filings code the title as Software Developers, SOC 15-1252. That is employer coding, not an OEWS FDE series.

## Official occupational wage series

None of these official series has an FDE occupation. Adjacent software-occupation wages are **not** FDE wages.

**BLS OEWS / SOC.** The 2018 SOC Direct Match Title File, opened 30 Dec 2026, has no “Forward Deployed Engineer.” Closest published occupation: **15-1252 Software Developers**, May 2025. Median annual wage **$135,980**; mean **$148,100**; 25th–75th **$105,210–$171,980**; employment **1,687,890**. OEWS wages are straight-time pay, not equity. [BLS OEWS](https://data.bls.gov/oesprofile/?areas=INDUSTRY%2CSTATE%2CMSA&major_group=150000&measure=13&occupation=151252&year=2025), [SOC Direct Match Title File](https://www.bls.gov/soc/2018/soc_2018_direct_match_title_file.xlsx)

**ONS ASHE.** ASHE 2026 provisional, released 22 Oct 2026, has no FDE line. Closest: SOC 2020 **2134 Programmers and software development professionals**. Full-time median annual gross **£59,862.50**. [ONS figure 5 download](https://www.ons.gov.uk/visualisations/dvc3663/fig05/datadownload.xlsx), [ASHE 2026 bulletin](https://www.ons.gov.uk/employmentandlabourmarket/peopleinwork/earningsandworkinghours/bulletins/annualsurveyofhoursandearnings/2026). UK Skilled Worker going rate for 2134 is **£54,700**. [GOV.UK Appendix Skilled Occupations](https://www.gov.uk/guidance/immigration-rules/immigration-rules-appendix-skilled-occupations)

**Statistics Canada / Job Bank.** NOC search found no FDE title. Closest published wage: **NOC 21231** software design engineer. Canada median **$57.69/hour**; low **$36.06**; high **$96.15**. Labour Force Survey, reference period 2024–2025; Job Bank updated 18 Nov 2026. [Job Bank](https://www.jobbank.gc.ca/marketreport/wages-occupation/5482/ca)

**Singapore MOM.** Occupational Wage Survey June 2025 tables, released 30 Jun 2026, list Software developer, not FDE. MOM salary-comparison extract, all industries, establishments with at least 25 employees: Software developer monthly gross median **S$7,808**; 25th–75th **S$5,994–S$11,092**. Gross wage includes allowances and overtime; excludes bonuses and employer CPF. [MOM tables](https://stats.mom.gov.sg/publications/statistical-tables-occupational-wages-2025/), [MOM comparison extract](https://eservices.mom.gov.sg/statshare/api/public/benchmarking/salary-comparison). Singapore’s 2027 Shortage Occupation List names FDE as an immigration category, not a wage series.

## International aggregator snapshots

Levels.fyi country markdown files still print `Location: United States` even when the FAQ names another country. Prefer the country FAQ and the local-currency median. Tiny samples are not market medians.

| Source | Figure | *n* / date | Flag |
| --- | --- | --- | --- |
| Levels.fyi UK markdown | Median TC **£144,733** | **38**; 30 Dec 2026 | Usable as a small self-reported UK TC sample. [UK markdown](https://www.levels.fyi/t/software-engineer/title/forward-deployed-engineer/locations/united-kingdom.md) |
| Levels.fyi Canada markdown | Median TC **CA$188,758** | **11**; 30 Dec 2026 | Tiny. [Canada markdown](https://www.levels.fyi/t/software-engineer/title/forward-deployed-engineer/locations/canada.md) |
| Levels.fyi India markdown | Median TC **₹25,22,369** | **13**; 30 Dec 2026 | Tiny. An earlier same-day pass listed ₹25,20,096. [India markdown](https://www.levels.fyi/t/software-engineer/title/forward-deployed-engineer/locations/india.md) |
| Levels.fyi Germany markdown | Median TC **€118,527** | *n* not shown; 30 Dec 2026 | Opaque sample. [Germany markdown](https://www.levels.fyi/t/software-engineer/title/forward-deployed-engineer/locations/germany.md) |
| Levels.fyi Singapore / Japan markdown | No median published | 30 Dec 2026 | No usable FDE median. |
| Indeed UK | Average **£107,577**; **£63,125–£183,330** | **270**; 20 Dec 2026 | Posting salaries. Live reopen later on 30 Dec 2026. One FAQ line still prints Lockheed Martin as **$162,845**; the company table prints **£162,845**. Earlier same-day readings printed £107,010 / n=264 / 13 Dec 2026 and £107,393 / n=269. Prefer the latest live dated headline and teach the oscillation. [Indeed UK](https://www.indeed.co.uk/career/forward-deployed-engineer/salaries) |
| Indeed Canada | Average **$152,274**; **$88,998–$260,536** | **145**; 20 Dec 2026 | York, PE **$282,361** and Burlington **$47,434** look like thin-city artifacts. [Indeed Canada](https://www.indeed.ca/career/forward-deployed-engineer/salaries) |
| Indeed India | Average **₹11,33,706** | **6**; 25 Nov 2026 | Tiny. Indeed previously said the India FDE sample was too small for a reliable median. [Indeed India](https://in.indeed.com/career/forward-deployed-engineer/salaries) |
| Indeed Singapore | Average **$136,807**; **$71,141–$263,084** | **172**; 18 Dec 2026 | Live reopen later on 30 Dec 2026. City rows still include Anson Road **$32,864**. The same day also served **$136,301 / n=162 / 10 Dec 2026**. Both snapshots appeared on 30 Dec 2026. Prefer the later dated headline and teach the oscillation. [Indeed Singapore](https://sg.indeed.com/career/forward-deployed-engineer/salaries) |
| Ravio, 16 Dec 2026 | Europe FDE base **+4%** vs SWE at same level and country | FDE *n* not published; data as of Nov 2026 | Illustrative UK P3 **£76,900**; Germany P3 **€86,800**. Ravio says these are SWE medians plus 4%, not FDE country benchmarks. [Ravio](https://ravio.com/blog/forward-deployed-engineer-salary) |

Glassdoor UK, Canada, India, Singapore, and Germany pages were not re-opened live on this pass. Earlier extracts showed modeled estimates with tiny samples and internal inconsistencies. Do not teach Glassdoor UK **£34,567**, Glassdoor Canada **$67,208**, or Glassdoor Singapore *n*=1 as market medians.

Indeed Germany’s FDE salary URL was not confirmed as an FDE series on this pass. Indeed Japan’s FDE salary URL was not re-opened.

## Posted ranges on live employer pages, 30 December 2026

These are advertised ranges, not market medians. Re-open the post before teaching a band.

U.S. live-post disagreements confirmed 30 December 2026: Snowflake ASHREQ-6764 printed $200,000–$287,500 on Careers and $200K–$270K on Ashby. AWS job 10618370 listed Seattle as a location and omitted Seattle from the printed pay table. OpenAI London printed no pay range; do not copy the U.S. $185,000–$300,000 band onto London. Detail: [04-labor-market-and-compensation.md](04-labor-market-and-compensation.md), [14-frontier-labs-and-big-tech.md](14-frontier-labs-and-big-tech.md).

**UK**
- Anthropic FDE London: **£225,000–£255,000** annual salary + equity. Live. [Greenhouse](https://job-boards.greenhouse.io/anthropic/jobs/5423029008)
- DeployCo FDE UK, London/Edinburgh: **£90,000–£150,000** + equity. Live. [DeployCo UK](https://deploy.co/careers/forward-deployed-engineer-uk)
- Ravio cited UK Ministry of Justice FDE I **£49,325–£53,081** and a London AI-platform FDE **£130,000–£170,000** base. Article examples, not a census.

**Europe, live employer pages 30 December 2026**
- OpenAI Deployment Company Cyber FDE, Paris: **€115,000–€200,000** + equity. [Ashby](https://jobs.ashbyhq.com/openai-deployment-company/cf5e0da6-fdd1-456c-a37c-74957510c6b5)
- Capgemini / Sogeti FDE, Groningen: up to **€8,200**/month gross including holiday pay and mobility. [Capgemini](https://careers.capgemini.com/job/Groningen-Forward-Deployed-Engineer/1456833733/)
- Sogeti Outcome Deployed Engineer, Utrecht: up to **€6,500**/month. Adjacent title. [Sogeti](https://careers.capgemini.com/job/Utrecht-Outcome-Deployed-Engineer/1458776833/)
- Cloudflare FDE Professional Services: Netherlands **€108,000–€149,000**; Portugal **€80,000–€110,000**. Solutions/TAM-leaning. [Cloudflare](https://job-boards.greenhouse.io/cloudflare/jobs/8472824)
- Google Cloud FDE III, Warsaw: **zł280,000–zł287,000** + 15% bonus + equity. [Google](https://www.google.com/about/careers/applications/jobs/results/98662620025758406-forward-deployed-engineer-iii-google-cloud)
- fonio FDE DACH, Vienna: **€65,000–€95,000** + equity. [Ashby](https://jobs.ashbyhq.com/Fonio/a6c3a50c-ba3b-464e-9c2b-38d322b52864)
- BCG X Forward Deployed AI Engineer, Milan: base at least **€54,000** + discretionary bonus. [BCG](https://careers.bcg.com/global/en/job/63384/Forward-Deployed-AI-Engineer-Italy-BCG-X)
- 10x Partners Senior FDE, Zurich: **CHF 120,000–150,000** + bonus. [10x Partners](https://www.10x-partners.com/careers/senior-fde-foundry-zurich)
- OpenAI London, Dublin, Paris, Munich, Zurich, and Madrid FDE pages printed no pay. Anthropic Paris and Munich printed no pay.

**Canada**
- Cohere FDE, Infrastructure Specialist: **CA$175,000–CA$385,000** + equity. Live. [Ashby](https://jobs.ashbyhq.com/cohere/be48aafc-9610-4ebd-8414-a0722a3cd59a)
- Cohere FDE, Infrastructure Specialist (Public Sector), Ottawa: **CA$215,000–CA$385,000** + equity. Live. 20–40% travel. Top Secret clearance strongly preferred. [Ashby](https://jobs.ashbyhq.com/cohere/52a2b83b-7537-4e88-af7b-e4e9630a96e0)
- Cohere FDE, Agentic Platform: headline **CA$175K–CA$385K**, multiple ranges. Live Ashby API tiers: Canada **CA$175K–CA$385K**; USA CA/NY/WA **$140K–$325K**; USA other states **$120K–$275K**. [Ashby](https://jobs.ashbyhq.com/cohere/1fa01a03-9253-4f62-8f10-0fe368b38cb9)
- Cohere FDE, Inference: headline **$140K–$415K**, multiple ranges. Live Ashby API tiers: USA CA/NY/WA **$150K–$325K**; USA other states **$140K–$295K**; Canada **$185K–$415K**, currency coded **USD**. Do not treat the $415K top as a U.S. band. [Ashby](https://jobs.ashbyhq.com/cohere/8df498e9-aba8-487f-80ba-362b492bad09)
- Cohere FDE, Agentic Platform (Korea): **₩230M–₩315M** + equity. Live Ashby API. Japan, Europe, Middle East, and UK Public Sector FDE posts listed; pay not displayed.
- Justworks Senior FDE Toronto: **CA$167,500–CA$235,000** base. Live. Internal AI enablement for Justworks International, not a vendor embed. [Greenhouse](https://boards.greenhouse.io/justworks/jobs/8289444)
- Indeed Canada listings on 30 Dec 2026 included Accenture Vancouver **$100,300–$216,700** and EY Toronto **$90,500–$171,000**.

**Singapore**
- OpenAI DeployCo FDE Singapore: **SGD 145,000–350,000** + equity. Live. The page title is Forward Deployed Engineer; the body also says Senior Applied AI Software Engineer. [DeployCo](https://deploy.co/careers/forward-deployed-engineer-sgp-singapore)
- MyCareersFuture, Google Asia Pacific GenAI FDE Singapore: **S$11,500–S$23,000 / month**; posted 16 Dec 2026; applications closed 30 Dec 2026. Government board listing. Google Careers Singapore pages checked this pass printed no pay. [MCF](https://www.mycareersfuture.gov.sg/job/forward-deployed-engineer-generative-ai-google-cloud-singapore-google-asia-pacific-5e889574c5b74a78a01f1e6f8d4cc66e)

**Japan**
- SoftBank / SB OAI Japan FDE: theoretical annual **¥8,123,000–¥20,346,200**; monthly **¥523,750–¥999,000**. Live. The annual figure includes bonus and special bonus. [SoftBank](https://www.softbank.jp/recruit/career/positions/detail/004813/)
- Finatext FDE: **¥9,000,000–¥20,000,000**. Live 30 Dec 2026. [Finatext](https://herp.careers/v1/finatexthd/N0C5AqAM6Qz1)
- FDX FDE: **¥8,000,000–¥18,000,000**. Posted 9 Jun 2026. [FDX](https://fd-x.co.jp/recruit/01-forward-deployed-engineer)
- SALT2 顧客常駐型AIエンジニア（FDE）: **¥6,000,000〜**. Posted 18 Oct 2026. [SALT2](https://salt-2.com/careers/jobs/fde)
- DeployCo FDE Australia: **A$135,000–A$360,000 + equity**. Live 30 Dec 2026. [DeployCo AUS](https://deploy.co/careers/forward-deployed-engineer-aus-sydney-australia)
- Utopia Group internal FDE, Kuala Lumpur: **RM3,500–RM12,000/month** by level. Posted 19 Aug 2026. [Utopia](https://utopiagroup.com.my/career/forward-deployed-engineer)
- Wysolink Taiwan FDE: **NT$1,000,000–1,800,000**. Updated 20 Dec 2026. Duties are inference/GPU deployment. [Wysolink](https://www.104.com.tw/job/976r0)
- FDE board, updated 3 Dec 2026: among 78 listed Japan FDE ads, **40%** published pay; median of published **upper** bounds **¥15,000,000**. Secondary index of range tops, not a median offer. [FDE board](https://westeria.jp/fde/salary/)

OpenAI London, Singapore, and Tokyo FDE pages, Palantir FDSE London, AWS FDE London and Singapore, and Anthropic Munich and Tokyo posts were live in the triangulation pass and printed no pay.

**China**
- SCMP, 25 Oct 2026: packages “approaching 1 million yuan (US$149,739).” Live page paywalls after the lede. Wayback body: ByteDance 35,000–65,000 yuan/month × 15 months, up to 975,000 yuan; Ant Digital 40,000–60,000 yuan/month. George Wang: advertised highs are “only a small part of the market.” Journalism and job ads, not a census. [SCMP](https://www.scmp.com/tech/tech-trends/article/3371925/chinas-tech-giants-are-paying-1-million-yuan-new-kind-ai-engineer), [Wayback](https://web.archive.org/web/20261026013350id_/https://www.scmp.com/tech/tech-trends/article/3371925/chinas-tech-giants-are-paying-1-million-yuan-new-kind-ai-engineer)

## GSA CALC ceilings, 30 December 2026

These are federal not-to-exceed hourly ceilings for vendors that list an FDE labor category. They are not wages paid. Palantir’s schedule uses Core Engineer, not FDE. Full award examples are in [23-procurement-patents-and-reference-records.md](23-procurement-patents-and-reference-records.md). [GSA CALC](https://buy.gsa.gov/pricing/qr/mas?q=Forward%20Deployed%20Engineer)

Live HTML search on 30 December 2026 returned **9** labor-category rows. Page percentiles for this query: 25th **$172.80**, median **$219.45**, 75th **$299.10**. Data date **12/30/2026**. The CALC API keyword `Forward Deployed` the same day returned **18** hits, including PAT V MACK “Forward Deployed Specialist” rows and duplicate schedule rows. Teach the keyword and the count.

| Vendor | Category | Ceiling / hour |
| --- | --- | --- |
| Morton Analytics | Junior Forward Deployed Engineer | $129.60 |
| Epitome Research and Innovations | IT Forward Deployed Engineer / Customer Solutions Engineer | $169.57 |
| Morton Analytics | Forward Deployed Engineer | $172.80 |
| Epitome Research and Innovations | IT Senior Forward Deployed Engineer / Customer Solutions Engineer | $204.48 |
| Epitome Research and Innovations | IT Forward Deployed Engineering Manager | $219.45 |
| 1 Inc. | Forward Deployed Engineer - Cloud (2 rows) | $299.10 |
| 1 Inc. | Forward Deployed Engineer - IT Services (2 rows) | $299.10 |

## What can be used

Use Levels.fyi **$230,000 / n=182 / 30 Dec 2026** as the current U.S. self-reported TC headline, and say the FAQ **$320,000** is inconsistent. Use Glassdoor U.S. **US$140,616 / n=702 / FAQ as of Dec 2026** only as a dated modeled total-pay estimate. Use Indeed **$177,405 / 21 Dec 2026**, Lightcast **$195,456**, LinkedIn listed **$199,000**, and Revelio **$193,000** as advertised or listed pay, not TC. Use H-1B LCA medians around **$155,000–$161,000** only as offered base on certified filings. Use WSJ / Christian & Timbers **$586,000–$1.45 million** only as a recruiter estimate for an elite slice. Use Reuters 26 February 2026 OpenAI base up to **$325,000** and Anthropic up to **$400,000** as dated lab reporting, not a market median.

Do not treat Levels.fyi Canada *n*=11, Levels.fyi India *n*=13, Indeed India *n*=6, or Glassdoor Singapore *n*=1 as reliable market medians. Do not substitute BLS **$135,980**, ASHE **£59,863**, Job Bank **$57.69/hour**, or MOM **S$7,808/month** for FDE pay.
