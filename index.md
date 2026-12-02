---
layout: default
title: MC635708-Ding Huiyuan
---

[Semester project](#population-ageing-and-facility-provision-in-macao) · [Tourism analysis](#project-showcase) · [Selected coursework](#selected-coursework) · [Peer review](#peer-review-and-improvement)

## About me

I am Ding Huiyuan, a student taking CISC7204 Data Science and Data Visualization. This portfolio presents two studies of Macao: a semester team project on ageing and facility provision and a coursework analysis of tourism and hotel occupancy.

## Technical skills demonstrated

- **Python and pandas:** reading CSV data, handling dates, aligning monthly observations, and validating data quality.
- **Spatial data preparation:** harmonizing statistical zones, matching facilities to zones, and validating counts.
- **NumPy and SciPy:** numerical analysis, correlation and sensitivity checks.
- **Matplotlib:** readable time-series, scatter, and comparison charts.
- **Data communication:** documenting sources, explaining findings, and distinguishing association from causation.

## Population Ageing and Facility Provision in Macao

**Semester project · Class M, Team 01 · Completed**

**Research question.** Across Macao's 23 land statistical zones, how does the share of residents aged 65 and over relate to the provision of elderly services, pharmacies, clinics and parks?

**My contribution.** As the team analyst, I acquired and validated official data, harmonized the statistical zones, matched facility records to zones, and calculated indicators and exploratory correlations. The study is shared work by Team 01. The public repository reproduces the main comparison using a zone-level summary.

![Scatter plot comparing the share of residents aged 65 and over with facilities per square kilometre in 23 zones.](assets/semester-project/area_density.png)

*Facilities per km² showed a moderate positive association with older residents' share (Pearson r = 0.411, p = 0.0514). Each point represents one statistical zone.*

![Scatter plot comparing the share of residents aged 65 and over with facilities per 1,000 older residents in 23 zones.](assets/semester-project/supply_per_1000.png)

*Facilities per 1,000 residents aged 65 and over showed little linear association with older residents' share (Pearson r = −0.042, p = 0.8484).*

**Limitations.** The census describes the 2021 population and the facility records were retrieved in 2026. Counts do not capture facility capacity or walking routes. Nearby zones can also have related values, so the correlation tests should be interpreted cautiously.

[View the semester project repository, data sources and reproduction instructions](https://github.com/DingHuiyuan-MC635708/data-science-project/tree/main/semester-project)

## Project showcase

### Visitor Arrivals and Hotel Occupancy in Macao

**Research question:** How did monthly visitor arrivals relate to hotel occupancy rates in Macao from January 2015 to December 2025?

**Status: Ongoing.** The reproducible descriptive analysis is available; seasonal, lagged, and room-supply analysis are future work.

**Data:** 132 matched months of public aggregate statistics from the Macao Statistics and Census Service (DSEC). The complete official snapshot was retrieved on 13 October 2026.

### Analysis methods

1. Align DSEC visitor-arrival and hotel-occupancy series by calendar month for January 2015–December 2025.
2. Check 132 consecutive unique months, missing values, plausible ranges, and exact agreement with the retained official response. No missing observations were imputed.
3. Calculate descriptive statistics and Pearson correlations for all months and three specified periods; compare time-series, scatter, and correlation charts. The fitted line describes association, not a validated forecast.

**At a glance:** 132 months · full-sample r = 0.947 · aggregate observational data cannot establish causation.

### Main finding

Months with more visitor arrivals generally had higher hotel occupancy. Across all 132 months, **Pearson r = 0.947**. Both indicators declined during 2020–2022 and recovered afterwards.

![Monthly visitor arrivals and hotel occupancy in two aligned panels, with 2020–2022 shaded.](assets/01_monthly_trends.png)

*Figure 1. The shared time axis shows the timing of the disruption and recovery; separate panels keep arrivals and percentages in their own units. Source: DSEC.*

![Scatter plot showing the positive association between arrivals and occupancy, distinguishing the 2020–2022 period.](assets/02_arrivals_vs_occupancy.png)

*Figure 2. Each point represents one month. The line summarizes a positive association; it does not establish that more visitors caused higher occupancy. Source: DSEC.*

### Why the period matters

The association varies by period: r = **0.808** for 2015–2019, **0.770** for 2020–2022, and **0.913** for 2023–2025. Looking at these periods helps interpret the full-sample value.

![Comparison of Pearson correlations across the full sample and three subperiods, including sample sizes.](assets/03_period_correlations.png)

*Figure 3. All three subperiods show positive association, but different strengths. These are descriptive correlations, not significance tests. Source: DSEC.*

## Limitations

**Correlation does not prove causation.** Seasonality, common trends, public policy, travel restrictions, changes in hotel-room supply, and serial dependence are not fully controlled. The COVID-19 disruption may affect the overall correlation. These are monthly aggregate statistics, so the analysis cannot infer individual visitors' behaviour. Total arrivals include same-day visitors who may not use hotels.

## Next improvements

- Examine overnight arrivals and hotel-room supply.
- Investigate seasonal and lagged relationships.
- Check historical revisions and changes in series definitions before extending the analysis.

The subperiod comparison for 2015–2019, 2020–2022, and 2023–2025 is already included above. A [data dictionary](https://github.com/DingHuiyuan-MC635708/data-science-project/blob/main/data/README.md) now explains the variables and units, alongside the [step-by-step reproduction guide](https://github.com/DingHuiyuan-MC635708/data-science-project#reproduce-the-analysis).

### Explore the work

[Open the project repository](https://github.com/DingHuiyuan-MC635708/data-science-project) · [Read the analysis and reproduction instructions](https://github.com/DingHuiyuan-MC635708/data-science-project#reproduce-the-analysis) · [View the original coursework](https://github.com/DingHuiyuan-MC635708/CISC7204-MC635708-2026GitHub/tree/main/cisc7204-Assgn01-2026-MC635708/proposal)

## Attribution and responsible use

The original CISC7204 Assignment 01 proposal is a pair project by **Ding Huiyuan and Duan Qingru**. Its proposed roles assign me coordination and data preparation, and my partner source verification and visualization review. This portfolio acknowledges that shared origin and presents an extended, reproducible version with documented AI assistance; it does not claim sole authorship of the original work.

The data source is [DSEC's Time Series Database](https://www.dsec.gov.mo/ts/), indicators 14023 and 13005. [DSEC's Tourism Statistics publication](https://www.dsec.gov.mo/getAttachment/499c7a1c-4b70-439e-a650-268f33dc0d27/E_TUR_FR_2025_Q4.aspx) permits reproduction of the statistical data when the source is quoted. No personal visitor or hotel records are published. Historical values can be revised; this analysis consistently uses its retained official snapshot.

[AI assistance record](https://github.com/DingHuiyuan-MC635708/data-science-project/blob/main/AI_USAGE.md)

## Selected Coursework

### How multiple tests inflate false positives

In 100,000 simulated studies, I compared the probability of at least one false positive across different numbers of independent tests. With 20 tests at the 5% threshold, the theoretical probability was 64.2%. Bonferroni adjustment brought it to 4.9%.

![Graph showing unadjusted false-positive risk increasing to near 100% and the adjusted risk staying near 5%.](assets/coursework/false_positive_risk.png)

[Read the multiple-testing notebook](https://github.com/DingHuiyuan-MC635708/data-science-project/blob/main/coursework/multiple-testing/analysis.ipynb)

### London and England house prices, 1995–2019

After checking that both monthly price series were complete, I compared annual averages and the ratio between them. London's price estimate rose from 1.40 times the England estimate in 1995 to 1.91 times in 2019.

![Two panels showing annual nominal house prices for London and England and the ratio between them from 1995 to 2019.](assets/coursework/london_england_prices.png)

Contains HM Land Registry data © Crown copyright and database right 2020. This data is licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

[Read the housing notebook](https://github.com/DingHuiyuan-MC635708/data-science-project/blob/main/coursework/london-housing/analysis.ipynb) · [View data sources and run instructions](https://github.com/DingHuiyuan-MC635708/data-science-project/tree/main/coursework)

## Peer review and improvement

A classmate's feedback, supplied on 14 October 2026, correctly identified the question, the positive association, and the correlation-versus-causation limitation. Following the suggestion to make limitations more visible and improve reproducibility documentation, this version separates **Limitations** and **Next improvements** into prominent sections and links a new data dictionary. The existing subperiod comparison is retained. [Read the feedback and change record](https://github.com/DingHuiyuan-MC635708/data-science-project/blob/main/PEER_FEEDBACK.md).

## Verification and assessment evidence

[Reproduction record](https://github.com/DingHuiyuan-MC635708/data-science-project/blob/main/VALIDATION.md) · [Requirement checklist](https://github.com/DingHuiyuan-MC635708/data-science-project/blob/main/ASSESSMENT_CHECKLIST.md) · [Computed result table](https://github.com/DingHuiyuan-MC635708/data-science-project/blob/main/results/correlations.csv)

Maintenance on 3 November 2026 restored the AI-assistance record, added direct feedback-commit links, explained the methods on this website, and made chart units and precision easier to read. These are later improvements; they do not change the original Moodle submission date.
