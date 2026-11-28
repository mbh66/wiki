---
title: "Concerns Register"
description: "A register of what the publics of the EU, the UK, the US, Canada, Australia, New Zealand and South Africa name as their main concerns, by domain, with the method: measure codes, trackers, selection rules, grades and limits."
aliases: ["concerns register", "concerns", "citizen concerns", "top-of-mind concerns"]
tags: ["landing", "concerns", "method"]
created: 2026-11-28
updated: 2026-11-28
cssclasses: [hide-folder-listing]
source_project: "BioConomy"
source_documents: ["Deep research report: Concerns Register, Citizen Concerns Across Seven Polities (28 November 2026)", "citizen-concerns-register-deep-research.md (version 0.5)"]
epistemic_status: "working-hypothesis"
---

The Concerns Register records, in each public's own terms, what the publics of seven polities name as their main concerns: the European Union, the United Kingdom, the United States, Canada, Australia, New Zealand and South Africa.

> [!note] Right of reply
> This page describes pollsters and their surveys only through their published releases, reports and data tables. No pollster has yet been invited to comment. Responses and corrections will be recorded on the page with their date. [MS] marks a figure taken from a pollster's release without its data tables.

## How the register works

Each concern has one page, generated from one row of the register's table. A reader picks a polity and sees its concerns grouped by domain and ranked within each domain. [[concerns/divergence|Where the Seven Publics Diverge]] sets the polities side by side.

### Domains

Every concern sits in one of seven domains:

- economy and cost of living
- security and geopolitics
- governance and political dysfunction
- information and technology
- climate and social cohesion
- public services and health
- crime and personal safety

Where a concern could fit two domains, the framing of the source question decides. Immigration is filed under security, and electricity in South Africa under public services. Each page notes the call.

### Measure codes

- `open-mip`: respondents name problems with no list offered. Examples are the Ipsos Issues Index, Gallup's most important problem question and, pending a questionnaire check, Afrobarometer.
- `ranked-list`: respondents choose two or three items from a list. Examples are Standard Eurobarometer QA3, Abacus Data and the Ipsos Issues Monitors in Australia and New Zealand.
- `rated-concern`: respondents rate their worry or the threat for each item read out. Examples are the European Parliament's Eurobarometer and the Lowy Institute Poll.

Ranks are set only within one tracker and one code. Concerns with rated figures alone sit after the ranked concerns in their domain, with a note saying so.

### Sources

Each polity has one primary tracker:

- EU: [[sources/eurobarometer-105-spring-2026|Standard Eurobarometer]]
- UK: the [[sources/ipsos-issues-index-november-2026|Ipsos Issues Index]]
- US: [[sources/gallup-midterm-issues-october-2026|Gallup's most important problem question]]
- Canada: [[sources/abacus-data-top-issues-october-2026|Abacus Data]]
- Australia and New Zealand: the Ipsos Issues Monitors ([[sources/ipsos-issues-monitor-australia-october-2026|Australia]], [[sources/ipsos-nz-issues-monitor-october-2026|New Zealand]])
- South Africa: [[sources/afrobarometer-r10-south-africa-2025|Afrobarometer]]

Global studies (the Gallup World Poll, Ipsos What Worries the World) serve as cross-checks only. Where one disagrees with a national tracker, the row keeps the national figure and the page records the difference. EU figures are EU-27 aggregates, and each EU page gives the highest and lowest member state by ISO 3166-1 alpha-2 code.

**Second trackers.** A polity's primary tracker supplies each row's figure where it measures the concern. Where it does not, or where the figure was not retrieved, the row is ranked by a second tracker, placed after the primary-tracker rows in that domain and marked in `notes`. Second-tracker figures for concerns the primary tracker already covers go in `supporting`. Single-answer questions (Léger, Economist/YouGov, Nanos) produce smaller shares than pick-three questions, so the register compares ranks across trackers and never shares.

**Rated cross-checks.** Pew's spring 2025 global threats survey supplies country-level `rated-concern` rows for Information and Technology and for climate where no polity tracker offers either item. These rows are stale (fieldwork before December 2025) and graded `[TBV]` until the country figures are checked against Pew's topline.

**Composite and context sources.** Edelman's Trust Barometer and OECD Risks that Matter enter no row. Edelman's 2026 edition is an online survey of 33,938 people in 28 countries; its South Africa report gives 73% with a moderate or higher sense of grievance. OECD's latest Risks that Matter wave ran in November and December 2024 across 27 countries, with geopolitical risk the top worry for 77% on average. Both are cited as context only.

**Currency.** A figure counts as current if its fieldwork ended on or after 1 December 2025. Figures from fieldwork ending on or after 1 December 2024 enter as stale. All South African rows stay stale until a newer face-to-face survey publishes. Each row gives the figure from about twelve months earlier on the same question, where one was found. Where none was found, the trend field stays empty.

**Grades.**

- [IC]: the figure was read from a pollster's data tables or confirmed by two independent sources.
- [MS]: the figure comes from a pollster's release, and the tables were not read.
- [TBV]: the figure is unconfirmed, including figures known only from the press.

The page status follows the grade: `documented-fact` for [IC], `working-hypothesis` for [MS] and `stub` for [TBV]. Most rows in this first tranche are [MS].

**Limits.**

- List questions depend on the options offered. No tracker here lists an information or technology item, and the Australian list has no governance item.
- House effects can reorder a top three. In the US, for example, a November 2026 Verasight poll found 42% naming prices.
- Online panels in South Africa reach a narrower population than face-to-face samples.
- Elections and price shocks moved several figures during fieldwork. Pages name such events only where the pollster does.

## The polities

- [[concerns/eu/index|European Union]]
- [[concerns/uk/index|United Kingdom]]
- [[concerns/us/index|United States]]
- [[concerns/ca/index|Canada]]
- [[concerns/au/index|Australia]]
- [[concerns/nz/index|New Zealand]]
- [[concerns/za/index|South Africa]]

## In the register

![[concerns.base]]

## The wiki's own reading

This section is the wiki's own reading of the register, and no poll makes these points. It notes which concerns, already named by each public, a bioregional practitioner could cite when describing local work to people outside it. No wiki page yet shows that any [[glossary/a-e/biohub|BioHub]] or project addresses any of these concerns, so a practitioner can say only which recorded concern the work sits near.

- South Africa: water supply ([[concerns/za/water-supply|ZA-WATER-SUPPLY]], 31%), electricity ([[concerns/za/electricity|ZA-ELECTRICITY]], 18%) and unemployment ([[concerns/za/unemployment|ZA-UNEMPLOYMENT]], 55%) are among the problems the public most wants government to address.
- New Zealand and Canada: healthcare is named by 45% ([[concerns/nz/healthcare|NZ-HEALTHCARE]]) and 33% ([[concerns/ca/healthcare|CA-HEALTHCARE]]).
- Australia, New Zealand, Canada and the EU: the cost of living leads ([[concerns/au/cost-of-living|AU-COST-OF-LIVING]], [[concerns/nz/cost-of-living|NZ-COST-OF-LIVING]], [[concerns/ca/cost-of-living|CA-COST-OF-LIVING]], [[concerns/eu/cost-of-living|EU-COST-OF-LIVING]]). Fuel prices are also named in Australia and New Zealand ([[concerns/au/petrol-prices|AU-PETROL-PRICES]], [[concerns/nz/petrol-prices|NZ-PETROL-PRICES]]).
- EU: the environment and climate change has low national salience at 7% ([[concerns/eu/environment-climate|EU-ENVIRONMENT-CLIMATE]]), and the same row's supporting figure shows 66% highly worried about disasters made worse by climate change.

Detail about particular places belongs on the [BioHubs directory](https://biohubs.bioconomy.earth).

## Related

- [[cases/index|Case Registers]]
- [[investors/index|Nature Investor Register]]
- [[disruption/index|Disruption]]
- [[disruption/20261107-early-november|Disruption Snapshot: Early November 2026]]
- [[research/south-africa-on-the-curve|South Africa on the Curve]]

## Sources

- European Commission (2026). [[sources/eurobarometer-105-spring-2026|Standard Eurobarometer 105, Spring 2026]]. https://europa.eu/eurobarometer/surveys/detail/3613
- European Commission (2025). Standard Eurobarometer 104, Autumn 2025. https://europa.eu/eurobarometer/surveys/detail/3378
- European Parliament (2026). [[sources/ep-eurobarometer-autumn-2025|EP Autumn 2025 Eurobarometer]]. https://europa.eu/eurobarometer/surveys/detail/3632
- Ipsos (2026, 20 November). [[sources/ipsos-issues-index-november-2026|Ipsos Issues Index, November 2026]]. https://www.ipsos.com/en-uk/inflation-concern-rises-join-immigration-biggest-issue-facing-britain
- Gallup (2026, 29 October). [[sources/gallup-midterm-issues-october-2026|The Issues Voters Say Matter Most This Midterm]]. https://news.gallup.com/poll/716333/issues-voters-say-matter-midterm.aspx
- Gallup (2026). World's Most Important Problem Report 2026. https://www.gallup.com/analytics/701519/worlds-most-important-problem-report.aspx
- Abacus Data (2026, 14 October). [[sources/abacus-data-top-issues-october-2026|Liberal 12-point lead holds as focus on Trump fades slightly]]. https://abacusdata.ca/liberal-12-point-lead-holds-as-focus-on-trump-fades-slightly/
- Ipsos Australia (2026). [[sources/ipsos-issues-monitor-australia-october-2026|Ipsos Issues Monitor, October 2026]]. https://www.ipsos.com/en-au/issuesmonitor
- Lowy Institute (2026). [[sources/lowy-institute-poll-2026|Lowy Institute Poll 2026]]. https://www.lowyinstitute.org/publications/2026-lowy-institute-poll
- Ipsos New Zealand (2026, 1 November). [[sources/ipsos-nz-issues-monitor-october-2026|Issues Monitor, October 2026]]. https://www.ipsos.com/en-nz/issues-monitor-october-2026
- Afrobarometer (2025, 16 October). [[sources/afrobarometer-r10-south-africa-2025|Majority of South Africans see their living conditions as bad]]. https://www.afrobarometer.org/wp-content/uploads/2025/10/News-release-Majority-of-South-Africans-see-their-living-conditions-as-bad-Afrobarometer-16oct25.pdf
- YouGov (2026). [[sources/yougov-gb-most-important-issues-tracker|YouGov: The Most Important Issues Facing the Country (GB Tracker)]]. https://yougov.com/en-gb/trackers/the-most-important-issues-facing-the-country
- YouGov (2026). [[sources/yougov-europe-top-issues-september-2026|YouGov: Europe Public Opinion Tracker, Top National Issues (September 2026)]]. https://yougov.com/en-gb/articles/54878-europe-public-opinion-tracker-top-national-issues
- YouGov (2026). [[sources/economist-yougov-november-2026|Economist/YouGov Poll, 9 to 11 November 2026]]. https://yougov.com/en-us/articles/55976-looking-to-2028-presidential-election-donald-trump-approval-nears-all-time-low-november-9-11-2026-economist-yougov-poll
- AP-NORC Center for Public Affairs Research (2025). [[sources/ap-norc-2026-priorities|AP-NORC: 2026, The Public's Priorities and Expectations]]. https://apnorc.org/projects/2026-the-publics-priorities-and-expectations/
- Pew Research Center (2026). [[sources/pew-national-problems-april-2026|Pew Research Center: Americans See Health Care Costs, Deficit, Inflation as Big Problems Facing the Nation]]. https://www.pewresearch.org/politics/2026/05/11/americans-see-health-care-costs-deficit-inflation-as-big-problems-facing-the-nation/
- Pew Research Center (2025). [[sources/pew-global-threats-2025|Pew Research Center: International Opinion on Global Threats (2025)]]. https://www.pewresearch.org/global/2025/08/19/international-opinion-on-global-threats/
- Pew Research Center (2025). [[sources/pew-ai-americans-2025|Pew Research Center: How Americans View AI and Its Impact on People and Society]]. https://www.pewresearch.org/science/2025/09/17/how-americans-view-ai-and-its-impact-on-people-and-society/
- Angus Reid Institute (2026). [[sources/angus-reid-federal-politics-march-2026|Angus Reid Institute: Federal Politics and Top Issues, March 2026]]. https://angusreid.org/federal-politics-canada-carney-poilievre-iran-financial-pressure-cost-of-living-inflation/
- Angus Reid Institute (2026). [[sources/angus-reid-climate-change-july-2026|Angus Reid Institute: Climate Change and Vote Intention, July 2026]]. https://angusreid.org/wp-content/uploads/2026/07/2026.07.28_vote_climate_change_final.pdf
- Léger (2026). [[sources/leger-omnibus-august-2026|Léger: Omnibus on the Trade War, August 2026]]. https://leger360.com/omni_tradewar_aug2026_10018480/
- Nanos Research (2026). [[sources/nanos-weekly-tracking-november-2026|Nanos Research: Weekly Tracking of Top National Issues, November 2026]]. https://niknanos.substack.com/p/politics-and-priorities-liberals
- Essential Research (2026). [[sources/essential-report-july-2026|Essential Report, July 2026 (as reported)]]. https://region.com.au/voters-not-impressed-with-taylor-one-nation-ai-or-labor-on-inflation-polling-shows/985336/
- Cameron, S., McAllister, I., Jackman, S., and Sheppard, J. (2025). [[sources/australian-election-study-2025|The 2025 Australian Federal Election: Results from the Australian Election Study]]. https://australianelectionstudy.org/wp-content/uploads/The-2025-Australian-Federal-Election-Results-from-the-Australian-Election-Study.pdf
- Statistics South Africa (2026). [[sources/stats-sa-gpsjs-2025-26|Statistics South Africa: Governance, Public Safety and Justice Survey 2025/26]]. https://www.statssa.gov.za/?p=19867
- Lefko-Everett, K. (2025). [[sources/ijr-reconciliation-barometer-2025|SA Reconciliation Barometer: 2025 Report]]. https://www.ijr.org.za/home/wp-content/uploads/2025/12/SA-Reconciliation-Barometer-Report-2025.pdf
- Afrobarometer (2025). [[sources/afrobarometer-ad1068-youth-2025|Afrobarometer Dispatch AD1068: South African Youth See Government as Failing on Job Creation]]. https://www.afrobarometer.org/wp-content/uploads/2025/10/AD1068-South-Africa-youth-see-government-as-failing-on-job-creation-Afrobarometer-31oct25.pdf
- Afrobarometer (2026). [[sources/afrobarometer-corruption-april-2026|Afrobarometer: South Africans See Corruption as a National Priority]]. https://www.afrobarometer.org/wp-content/uploads/2026/04/News-release-South-Africans-see-corruption-as-a-national-priority-give-government-worst-score-in-Africa-for-tackling-it-Afrobarometer-13apr26-1.pdf
- Edelman Trust Institute (2026). [[sources/edelman-trust-barometer-2026|2026 Edelman Trust Barometer]]. https://www.edelman.com/trust/2026/trust-barometer
- OECD (2025). [[sources/oecd-risks-that-matter-2024|OECD: More Effective Social Protection for Stronger Economic Growth (Risks that Matter 2024)]]. https://www.oecd.org/en/publications/more-effective-social-protection-for-stronger-economic-growth_3947946a-en.html
- National Centre for Social Research (2024). [[sources/natcen-bsa-41-damaged-politics|British Social Attitudes 41: Damaged Politics?]]. https://natcen.ac.uk/publications/bsa-41-damaged-politics
- 1News (2026). [[sources/onenews-vote-compass-2026|1News Vote Compass 2026: Priorities by Generation]]. https://www.1news.co.nz/2026/10/09/vote-compass-what-are-the-priorities-for-voters-of-different-generations/
- Wellbeing Economy Alliance Aotearoa (2026). [[sources/weall-talbot-mills-2026|Talbot Mills Polls for the Wellbeing Economy Alliance Aotearoa, 2025 and 2026]]. https://www.weall.org.nz/polling/press-release-polls-show-nzers-want-long-term-solutions-a-new-economy-and-further-tax-on-the-ultra-rich-hpcf2

## Provenance

Built on 28 November 2026 from a deep research run under version 0.5 of the instructions `citizen-concerns-register-deep-research.md`.

**Local files.** The run's corpus was read from the local Quartz repo on 28 November 2026: `llms.txt`, `research/south-africa-on-the-curve.md`, `cases/index.md`, `investors/index.md`, `disruption/index.md` and `disruption/20261107-early-november.md`. No page was fetched from the published site; the run's fetcher could not read the glossary there, and it never reached the `sources/` folder. Both were read locally after the run: neither proposed glossary term exists yet, and none of the main trackers had a source page, so nine source pages were created with the register.

**Method.** The run used web searches and fetches of pollster pages. One sub-search read the Standard Eurobarometer 105 data annex, and the Eurobarometer 104 values were derived from the changes published in that annex. The run ran out of turns before its enrichment step, so the [MS] and [TBV] grades stand as first recorded.

**Not reached.** The search budget ran out before these sources could be read: YouGov, British Social Attitudes, Pew, AP-NORC, Angus Reid, Nanos, Léger, Environics, Essential, Roy Morgan, the Australian Election Study, 1News Verian, Talbot Mills, the New Zealand Election Study, the IJR Reconciliation Barometer, the HSRC South African Social Attitudes Survey, the Statistics South Africa Victims of Crime Survey, OECD Risks that Matter and Edelman. Their absence reflects that budget and says nothing about their quality. A second pass the same day read them; see below.

**Editorial decisions.** The first tranche holds 38 rows and the second adds 40, for 78 in all. Figures the run found and did not turn into rows are listed on the polity pages and in the divergence table. Question wording is written in full on every page where the run's table pointed to another row. Pages describe concerns only in the source's words and take no position on whether any concern is justified.

**Second pass.** A second research pass on 28 November 2026 searched nineteen secondary sources by web search and fetched each pollster's own release or report where one could be found. Figures were read through an automated page reader; Pew country figures came from a PDF topline by the same means and are graded `[TBV]` for that reason. Excluded: Roy Morgan's issues series (latest public edition covers the September quarter of 2024), the 2023 New Zealand Election Study and British Social Attitudes trust figures for 2024 (all outside the window); 1News Vote Compass (opt-in, used only as supporting evidence); Marquette, KFF and JWS Research (outside the source list). The second tranche also revised 29 entries on first-tranche pages (supporting figures, age splits, four corrected US sample entries and three re-rankings), each noted on its page with a source. Thirteen of its rows use shares the first pass found and held back, which this pass did not re-read; their notes say so.
