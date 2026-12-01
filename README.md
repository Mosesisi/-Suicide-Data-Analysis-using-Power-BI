# Suicide Data Analysis using Power BI

A data visualisation project exploring global suicide trends by gender, age and generation using Power BI.

**Understanding global suicide trends across gender and generations (2009–2012)**

![Power BI dashboard — Clarity Care Suicide Analytics](images/dashboard.png)

> If you or someone you know is struggling, please reach out for help. In the UK, Samaritans can be contacted free, day or night, on 116 123.

## Project overview

This project explores global suicide trends using a Power BI dashboard built on publicly available data. The aim is to analyse the demographic patterns of suicide across gender, age and generation groups, and to generate insights that could support mental health policy decisions, public awareness and resource allocation.

**Key question:** Which demographic groups are most affected by suicide, and what patterns can be observed in the data between 2009 and 2012?

## Key insights

| Metric | Insight |
|---|---|
| Total suicides | 6.75 million |
| Countries covered | 101 |
| Most affected generation | Boomers — 2.28 million suicides (33.89%) |
| Most affected age group | 35–54 years — 1.95 million suicides |
| Gender disparity | Males contributed 77% of suicides |
| Least affected generation | Generation Z — 15,863 suicides |

The Key Influencers visual shows suicide numbers were most likely to increase when the generation was Boomers, and when sex was male. Boomers accounted for 33.89% of all suicides in the dataset.

These are descriptive findings from the dataset as supplied. They describe patterns in the data; they do not by themselves establish why those patterns occur.

## Dataset

- **File:** `SuicidalDataset (1).csv`
- **Source:** compiled from open-source records (publicly available data)
- **Coverage:** 101 countries, 2009–2012
- **Fields:** country, year, sex, age group, generation, suicide count (`suicides_no`), population, GDP and related indicators — see the data dictionary below

### Data dictionary

| Column | Description |
|---|---|
| `country` | Country name |
| `year` | Year of the record (2009–2012) |
| `sex` | Male / Female |
| `age` | Age group (e.g. 5–14, 15–24, 25–34, 35–54, 55–74, 75+ years) |
| `generation` | Generation (G.I. Generation, Silent, Boomers, Generation X, Millennials, Generation Z) |
| `suicides_no` | Number of suicides recorded |
| `population` | Population for that country, year, sex and age group |
| `suicides/100k pop` | Suicides per 100,000 population |
| `gdp_for_year` | GDP for the year (as supplied in the source data) |
| `gdp_per_capita` | GDP per capita (as supplied in the source data) |
| `country-year` | Combined country and year key |

Data was cleaned and structured using Power BI's Power Query Editor.

## Methods

1. Loaded and cleaned the source CSV in Power Query Editor (type checks, removing blanks/duplicates, standardising generation and age-group labels).
2. Built a data model in Power BI Desktop, with measures in DAX (for example, total suicides and suicides per 100k).
3. Built the dashboard with bar/column charts by generation, gender and age, a country view, a trend over years, a decomposition tree (sex → age) and a Key Influencers visual to explore what drives higher suicide counts.
4. Exported the dashboard to PDF — see `Sucide data Analysis.pdf` (the original export filename, kept as supplied).

**Note:** the `.pbix` Power BI file is not included in this repository. The dashboard is shown here via the screenshot above and the PDF export.

## Tools and skills used

- Power BI Desktop — data modelling and dashboard creation
- Power Query Editor — data transformation and cleaning
- Key Influencers visual — detecting patterns and drivers
- DAX — custom measures
- Data storytelling — communicating insights clearly and sensitively

## Limitations

- The data covers 2009–2012 only, so findings may not reflect current trends.
- Counts are as recorded in the source data; recording and reporting practices vary by country and over time.
- Generation and age-group breakdowns are descriptive — they show who is most affected in this dataset, not why.
- The "14,293.42% higher" figure in the original summary is a direct ratio of Boomer to Generation Z totals in this dataset; it should be read alongside the absolute numbers (2,283,228 vs 15,863), not on its own.

## Files in this repo

- `README.md` — this file
- `SuicidalDataset (1).csv` — the dataset
- `Sucide data Analysis.pdf` — the original dashboard export (PDF)
- `images/dashboard.png` — dashboard screenshot
- `LICENSE` — MIT licence

## Licence

MIT — see `LICENSE`.
