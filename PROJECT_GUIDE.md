# Project guide: storm overflow spills in England, 2020–2025

Work through the steps in order. Tick each box when it's done.

---

## Step 1: Topic and research questions ✅

**Topic:** An investigation into storm overflow sewage spills in England from 2020 to 2025. It uses data visualisation to explore how their frequency and duration vary over time, between water companies and with rainfall.

**Aim:** Find out whether the recent changes in spills reflect better sewer performance, or mostly reflect the weather.

**Research questions** (PGT needs 3–5; drop Q4 if you're not PGT):

1. **Time:** How did the frequency and duration of spills per overflow change between 2020 and 2025?
2. **Companies:** How do spill frequency and duration differ between the 10 water and sewerage companies, and are their rankings stable from year to year?
3. **Rainfall:** How strongly is annual regional rainfall associated with spill frequency and duration?
4. **Concentration:** What share of total spill hours comes from the worst 10% of overflows, and are they the same sites each year?

**Objectives:**
- Combine six years of Environment Agency spill returns into one clean dataset.
- Join that to Met Office regional rainfall.
- Describe the data with summary statistics and exploratory charts.
- Present the key findings with a few clear explanatory charts.
- Evaluate how reliable the data is, and what it can and can't show.

**Key terms to define in the report:**
| Term | Meaning |
|---|---|
| Storm overflow (CSO) | A relief point that lets diluted sewage leave the sewer during heavy rain, so it doesn't back up into homes |
| Event Duration Monitor (EDM) | A sensor that records when, and for how long, an overflow discharges |
| Spill count (12/24 method) | The first 12 hours of a discharge count as 1 spill, then each further 24-hour block counts as 1 more. It is a counting rule, not a count of real events |
| Spill duration | Total hours the overflow discharged in the year |
| EDM operation % | The share of the year the monitor was working. Below 90% means the data is incomplete |
| WaSC | Water and sewerage company |

---

## Step 2: Find and download the data ✅

| File | Source | Folder |
|---|---|---|
| EDM Storm Overflow Annual Returns, one per year 2020–2025 | Environment Agency, [Defra data services](https://environment.data.gov.uk/dataset/21e15f12-0df8-4bfc-b763-45226c16a8ac) (Open Government Licence) | `data/raw/edm/` |
| EDM Long-term Trends 2016–2025 (official totals, used to check my cleaning) | Same page | `data/raw/edm/` |
| Monthly regional rainfall, areal series from HadUK-Grid | Met Office National Climate Information Centre, [UK and regional series](https://www.metoffice.gov.uk/pub/data/weather/uk/climate/datasets/Rainfall/date/England.txt) (one text file per region) | `data/raw/rainfall/` |

Downloaded on 19 December 2026. Record this date in the report, because the EA revises the files (Anglian Water's figures were revised in August 2026).

**Format notes (useful for the Data section):**
- 2020 has one Excel file per company, with fewer columns, and the monitor-working figure is stored as a fraction.
- 2021–2024 have one Excel workbook with a sheet per company. The header row moves, and new columns are added each year.
- 2025 has an "All WaSC" sheet, with its header on row 7.
- Spill duration is stored as decimal hours in some years, `hh:mm:ss` text or time values in others, and `"21 days, 11:00:00"` in others.
- The rainfall files are fixed-width text with 5 header lines.

---

## Step 3: Clean and combine the data ✅ (notebook sections 1–3)

Run `storm_overflows_analysis.ipynb` from the top. It:
1. Reads all six years into one table, with one row per overflow per year.
2. Gives the columns the same names, standardises the company names and converts durations to hours.
3. Converts the monitor-working figure to a percentage, and flags monitors working under 90% of the year.
4. Removes overflows with no spill data (no monitor yet, or no return), and logs how many were removed each year.
5. Converts grid references to map coordinates (for the map in Step 5).
6. **Checks my totals against the EA's official figures.** 2022–2025 match exactly, and 2020–2021 are within about 0.1%.
7. Loads the rainfall data and matches each company to a Met Office region.
8. Saves the clean files to `data/clean/`.

---

## Step 4: Exploratory visualisation ☐ (notebook section 4)

Aim to understand the data before deciding what story to tell.

- [ ] Descriptive statistics table by year (mean, median, standard deviation, max). *Started in the notebook.*
- [ ] **Histogram** of spills per overflow. Expect strong right skew, so also try a log scale.
- [ ] **Box plot** of spills per overflow by company, on a log scale.
- [ ] **Bar chart** of average hours per overflow by company, sorted.
- [ ] **Pie chart** of the share of overflows in spill bands (0, 1–10, 11–60, over 60). These are ordinal categories.
- [ ] **Scatter plot** of rainfall (% of normal) against average spills, one point per company-year.
- [ ] Look at asset type (a nominal variable): do spills differ between treatment works and sewer network overflows?

## Step 5: Explanatory visualisation ☐ (notebook section 5)

Pick the 4–6 charts that answer the questions best, and polish them: clear titles that state the finding, labelled axes with units, readable fonts and colour-blind-safe colours.

- [ ] **Q1: time series.** Average spills and hours per overflow by year, with England rainfall on the same chart or a panel beside it.
- [ ] **Q2: heatmap.** Company × year, coloured by average hours, showing whether rankings stay stable.
- [ ] **Q3: scatter with trend line and correlation (r).** Say "associated with", not "caused by".
- [ ] **Q4: cumulative share curve** (Lorenz-style) of spill hours, and overlap between the top 10% of sites in 2024 and 2025.
- [ ] **Advanced: map** of overflow locations, coloured by spill hours.
- [ ] Save every figure to `figures/` as a numbered PNG (`fig01_...png`).
- [ ] For each chart, write one line on why it suits human perception (for example: position on a common scale is read most accurately; avoid 3D and pie charts with many slices).

## Step 6: Write the report ☐

Use `report/report_outline.md`. Write it in Word or Google Docs, embed the figures from `figures/`, then export to PDF. 3000–3500 words (PGT) or 2000–2500 words otherwise. Include the GitHub link near the top.

## Step 7: Put it on GitHub ☐

1. Create a new **public** repository on github.com, for example `storm-overflows-england`.
2. In this folder, run these commands, replacing `<your-repo-url>` with your repository's address:
   ```powershell
   git init -b main
   git add .
   git commit -m "Storm overflow analysis"
   git remote add origin <your-repo-url>
   git push -u origin main
   ```
3. Check that the notebook, `data/` and `figures/` all show on GitHub. The `.zip` downloads are left out on purpose, because the extracted files are already included.

---

## Folder map

```
storm-overflows-project/
├── PROJECT_GUIDE.md                 ← this file
├── README.md                        ← short summary for GitHub
├── storm_overflows_analysis.ipynb   ← all the code
├── data/
│   ├── raw/edm/                     ← EA spill returns 2020–2025 + trends
│   ├── raw/rainfall/                ← Met Office regional rainfall
│   └── clean/                       ← files made by the notebook
├── figures/                         ← saved charts for the report
└── report/
    ├── report_outline.md            ← section plan and word budget
    └── references.md                ← sources (Harvard style)
```

## How to open the notebook

```powershell
cd $HOME\Downloads\storm-overflows-project; C:\Users\willi\miniconda3\Scripts\jupyter.exe lab
```
Use the miniconda Python kernel, which has pandas, matplotlib, seaborn, scipy and openpyxl installed.
