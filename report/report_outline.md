# Report outline (target ~3,300 words for PGT)

Put the GitHub repository link under the title. Number every figure, give it a caption, and refer to it in the text.

| # | Section | Words | What goes in it | Marking scheme point |
|---|---|---|---|---|
| 1 | Introduction | 350 | What storm overflows are and why they matter (public concern, river health, the 2025 "35% fewer spills" headline that came in a dry year). The aim of the project | Research topic: domain summary |
| 2 | Background and literature | 550 | Synthesise 5–7 sources (`references.md`): system under-capacity (Giakoumis & Voulvoulis 2023); count and duration are poor proxies for pollution (2026 paper); how monitoring grew and its limits (NAO 2021; EA); the 2050 target of about 10 spills a year (Defra); spills missed by monitors (Hammond et al. 2021) | References to contextualise; academic literature |
| 3 | Research questions and key concepts | 300 | The 4 questions and objectives from `PROJECT_GUIDE.md`. Define CSO, EDM, the 12/24 counting rule, spill duration, EDM operation % | Research questions; define concepts |
| 4 | Data | 650 | 4.1 Sources and how you found them. 4.2 Format (Excel per year, changing layout; rainfall text files). 4.3 Cleaning steps, including the table of rows removed. 4.4 Validation against the EA's official totals. 4.5 Critical evaluation (see below). 4.6 Combining spill and rainfall data | Data, including the "advanced: combine sources" point |
| 5 | Exploratory analysis | 550 | Variables table (name, type: nominal, ordinal or ratio, units). Descriptive statistics. Histogram, box plot, bar chart, pie chart, first scatter plot. What you noticed (skew, outliers, company differences) | Exploratory visualisation; all variable types |
| 6 | Findings (explanatory) | 650 | One sub-section per question, each with 1–2 polished figures: Q1 time series; Q2 heatmap; Q3 scatter with r; Q4 concentration curve; map. One line per figure justifying the chart choice in terms of human perception | Explanatory visualisation; advanced chart; perception |
| 7 | Conclusion and evaluation | 350 | Key findings in plain words. Evaluate your process and charts. What you learned. What you'd improve (daily start–stop data, a finer rainfall match, linking to water quality) | Conclusion and evaluation |
| – | References | – | Harvard style, 5–7 or more | References (10%) |

## Points for the data evaluation (4.5)

- **Self-reported:** water companies submit the data themselves, and the EA says it reflects "best available information" at the time. Anglian's 2025 data was revised in August 2026.
- **Monitoring coverage grew:** about 12,100 overflows returned data in 2020, against 14,239 in 2025. Raw totals rise partly because more sites are monitored, so compare **averages per overflow**, and check the results on sites present in every year.
- **Faulty monitors:** monitors working under 90% of the year undercount spills. Show results with and without them.
- **12/24 counting rule:** one long discharge can count as several "spills". Report duration as well as count.
- **Format changes:** column layout, units and duration formats change each year, so cleaning has to handle each year separately. A few duration cells hold several values (for example `"191.18/133.21"`) and are set to missing.
- **No pollution volume:** EDM records when an overflow discharges, not how much, so it says nothing direct about harm.
- **Rough rainfall match:** each company is matched to one Met Office region, and company areas don't line up exactly with regions (DCWW's English sites are the roughest match). There are only 60 company-years, so the rainfall link is an association, not proof of cause.
- **Reliability is still good overall:** my totals match the EA's published national figures (exact for 2022–2025, within 0.1% for 2020–2021).

## Figure checklist

All saved in `figures/`. Eleven is a lot for one report, so choose the ones that support your argument (Figures 7–11 answer the questions; the brief also asks for a histogram, box, bar, pie and scatter).

- [x] Fig 1: Spills per overflow, histogram
- [x] Fig 2: Spills by company, box plot
- [x] Fig 3: Average hours by company, bar chart
- [x] Fig 4: Spill bands, pie chart
- [x] Fig 5: Rainfall against spills, scatter plot
- [x] Fig 6: Spills by type of overflow, bar chart
- [x] Fig 7: National trend with rainfall, time series (Q1)
- [x] Fig 8: Company by year, heatmap (Q2)
- [x] Fig 9: Rainfall trend with 2022 and 2025 highlighted, scatter plot (Q3)
- [x] Fig 10: Concentration of spill hours, cumulative curve (Q4)
- [x] Fig 11: Map of overflows
