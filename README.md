# Elaghbash
Comparing reported COVID-19 deaths per million across Sudan, Egypt, Kenya, and South Africa in 2022, using Our World in Data. Includes raw data, Excel workbook, charts, and findings.
# Reported COVID-19 Deaths in Sudan, Egypt, Kenya, and South Africa (2022)

**Author:** Abdelhafiz Elaghbash Merghany Ahmed  
**Project:** Graduation Project — Public Health Data Analysis  
**Repository:** [INSERT YOUR GITHUB REPO URL]

---

## Research Question

Which COVID-19 death comparisons should a public-health editor publish for Sudan, Egypt, Kenya, and South Africa during 2022 — and what should readers know when interpreting them?

## Chosen Measure

**Cumulative reported COVID-19 deaths per million people** (Our World in Data, `total_deaths_per_million`).

**Why this measure?** The four countries differ enormously in population (Egypt ~112.6 million, South Africa ~62.4 million, Kenya ~54.3 million, Sudan ~49.4 million). Absolute death counts would make more populous countries look worse and could be misread as "more severe outbreak." Deaths per million allows a fairer comparison and is simple enough for a dashboard.

## Data Source

- **Source:** Our World in Data — COVID-19 deaths
- **Download URL:** https://ourworldindata.org/grapher/total-deaths-per-million.csv
- **Download date:** [INSERT DATE]
- **Raw extract:** `data/raw/owid-total-deaths-per-million-2022-four-countries.csv` (unmodified copy kept for reproducibility)

## Key Findings

| Country | Population (2022) | Cumulative Deaths | Deaths per Million (end-2022) |
|---|---|---|---|
| South Africa | 62,378,417 | 102,595 | **~1,644** |
| Egypt | 112,618,252 | 24,802 | **~220** |
| Kenya | 54,252,458 | 5,678 | **~105** |
| Sudan | 49,383,344 | 4,994 | **~101** |

1. **South Africa's reported death burden per million is roughly 16 times Sudan's and Kenya's, and about 7.5 times Egypt's.**
2. **But Sudan's case fatality rate (~7.9%) is far higher than South Africa's (~2.7%).** High CFR combined with low reported deaths per million points to **under-detection and weak surveillance**, not a milder outbreak.
3. A formal assessment of Sudan's COVID-19 surveillance system rated it **weak**: 74% of cases missing date of onset, 9% missing date of death, and only 24% reported in a timely manner.

## Recommendation for the Editor

Publish the **deaths-per-million** comparison, but frame it explicitly as a measure of **reporting and detection capacity**, not as a ranking of true pandemic severity. Add a caveat that Sudan's low figure is very likely a substantial underestimate, and Egypt's reported deaths may also be far below true mortality.

**Suggested dashboard wording:**  
> "South Africa reported the highest COVID-19 death burden per million, which at least partly reflects its stronger testing and death-reporting system. Sudan's low figure is very likely a severe underestimate."

## Limitation That Matters to the Editor

**Reported deaths ≠ true deaths, and the gap runs in different directions across countries.**

- **Sudan:** Surveillance system rated weak; reported deaths likely severely underestimated.
- **South Africa:** Relatively strong rapid mortality surveillance, yet research estimates excess natural deaths of 283,000–295,000 (2020–2022), meaning official reports still understate true impact.
- **Egypt:** A WHO report estimated excess deaths in 2020–2021 were about 10 times the officially reported COVID-19 deaths.
- **Kenya:** Incomplete vital registration; excess mortality estimates rely on extrapolation or local HDSS data.

## Cleaning Decisions and Data Handling

- Kept the raw OWID CSV unmodified in `data/raw/`.
- Filtered `Entity` to the four countries and `Year` = 2022.
- Checked for negative values and reporting artifacts; flagged flat periods caused by reporting cadence.
- When summarizing cumulative per-million values over time, used **average / end-of-year value**, not sum, to avoid inflating figures.
- Documented all decisions in the `Cleaning Log` sheet of the workbook.

## Repository Structure
