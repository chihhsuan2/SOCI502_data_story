# Unemployment of Tertiary-Educated Immigrant Women in OECD Countries

A short, reproducible data story for **SOCI 502** at the University of British Columbia. It asks whether tertiary education protects foreign-born women from unemployment to the same extent as native-born women, and how this gap varies across countries.

**Author:** Chih-Hsuan Chang

### R packages

```r
install.packages(c("tidyverse", "here", "ggrepel", "knitr", "kableExtra", "tinytex"))
```

### Reproduce the data story

```bash
git clone https://github.com/chihhsuan2/SOCI502_data_story.git
```

1. Open `SOCI502_data_story.Rproj` in RStudio.
2. Open `scripts/06-data_story_final.qmd` and click **Render**.

The cleaned data (`data/clean_data.csv`) are already included, so the final data story renders on its own. To rebuild the cleaned data from the raw file first, render `scripts/02-data_cleaning.qmd` before step 2.

All file paths use the [`here`](https://here.r-lib.org/) package, so the documents render on any computer without changing paths.

---

## Research Question

> Does tertiary education protect foreign-born women from unemployment to the same extent as native-born women, and how does this gap vary across countries?

**Main finding:** In every country with available data, tertiary-educated foreign-born women aged 25–64 have higher unemployment rates than native-born women. The gap is smallest in Australia, the United States and New Zealand, and generally larger in European countries.

---

## Data

> [Open the dataset in the OECD Data Explorer](https://data-explorer.oecd.org/vis?lc=en&df%5Bds%5D=dsDisseminateFinalDMZ&df%5Bid%5D=DSD_EAG_LSO_EA%40DF_LSO_NEAC_UNEMP_MIGR&df%5Bag%5D=OECD.EDU.IMEP&dq=AUS%2BAUT%2BBEL%2BCAN%2BCHL%2BCOL%2BCRI%2BCZE%2BEST%2BFRA%2BDEU%2BGRC%2BHUN%2BIRL%2BITA%2BLVA%2BLTU%2BLUX%2BMEX%2BNLD%2BNZL%2BNOR%2BPOL%2BPRT%2BSVK%2BSVN%2BESP%2BSWE%2BCHE%2BGBR%2BUSA%2BBGR%2BROU.M%2BF.Y25T34%2BY35T44%2BY55T64%2BY45T54%2BY25T64.ISCED11A_0T2%2BISCED11A_3_4%2BISCED11A_5T8....NB%2BFB......OBS...A3&lom=LASTNOBSERVATIONS&lo=1&pd=2023,2023&to%5BTIME_PERIOD%5D=true&lb=nm&vw=ov)

| | |
|---|---|
| **Source** | OECD Data Explorer, *Education at a Glance* database |
| **Dataset** | `DSD_EAG_LSO_EA@DF_LSO_NEAC_UNEMP_MIGR` |
| **Indicator** | Unemployment rate (% of the labour force in each subgroup) |
| **Year** | 2023 |
| **Coverage** | 31 OECD and partner countries |
| **Breakdowns** | Sex, age group, educational attainment, place of birth |
| **Accessed** | October 2026 |


### Files in `data/`

| File | Description |
|---|---|
| `raw_data_1027.csv` | Raw download from the OECD Data Explorer (codes only, 50+ columns). Includes foreign-born adults split by age at arrival. |
| `clean_data.csv` | Cleaned data produced by `scripts/02-data_cleaning.qmd`. One row per country × sex × age group × education × birthplace. |


### Variables in `clean_data.csv`

| Variable | Type | Values |
|---|---|---|
| `country` | character | Full country name (31 countries) |
| `sex` | character | `female`, `male` |
| `age` | character | `25-34`, `35-44`, `45-54`, `55-64`, `25-64` (the last is the total of the four groups) |
| `edu` | character | `below upper secondary`, `upper secondary`, `tertiary` |
| `birth` | character | `native-born`, `foreign-born` |
| `unemp_rate` | numeric | Unemployment rate in %; `NA` where the OECD did not publish a value |
| `region` | character | North America, Latin America, Oceania, Western Europe, Northern Europe, Southern Europe, Eastern Europe |


### Missing values

The OECD does not publish values for groups below its reliability or confidentiality thresholds (OECD, 2023, *Education at a Glance 2023 Sources, Methodologies and Technical Notes*). Missing values are not imputed; comparisons keep only combinations with values for both native-born and foreign-born women.

---

## Repository Structure

```
SOCI502_data_story/
├── README.md                      # This file
├── SOCI502_data_story.Rproj       # RStudio project (sets the project root for here())
├── references.bib                 # Bibliography: OECD data, OECD methods notes, literature, R packages
├── data/
│   ├── raw_data_1027.csv          # Raw OECD data
│   └── clean_data.csv             # Cleaned data used in the analysis
└── scripts/
    ├── 01-simulate_data.qmd       # Milestone 1: research plan and simulated data
    ├── 02-data_cleaning.qmd       # Data cleaning and tests (writes data/clean_data.csv)
    ├── 03-EDA_data.qmd            # Exploratory data analysis and missing-value checks
    ├── 04-Milestone2.qmd          # Milestone 2: cleaning, tests and EDA in one document
    ├── 05-data_story_draft.qmd    # Draft data story (peer review)
    └── 06-data_story_final.qmd    # Final data story
```

### Workflow

| Step | Script | Input | Output |
|---|---|---|---|
| 1. Plan and simulate | `01-simulate_data.qmd` | — | Simulated data (in memory) |
| 2. Clean and test | `02-data_cleaning.qmd` | `data/raw_data_1027.csv` | `data/clean_data.csv` |
| 3. Explore | `03-EDA_data.qmd` | `data/clean_data.csv` | Exploratory tables and graphs |
| 4. Write | `06-data_story_final.qmd` | `data/clean_data.csv` | Final data story (PDF) |

`04-Milestone2.qmd` and `05-data_story_draft.qmd` are earlier course submissions kept for the record.

### Cleaning steps (`02-data_cleaning.qmd`)

1. Recode `SEX` (`F`/`M`) into `female`/`male`.
2. Recode `AGE` codes (e.g. `Y25T34`) into age groups.
3. Recode ISCED 2011 codes into three levels of educational attainment.
4. Convert three-letter country codes into country names.
5. Recode `BIRTH_PLACE` (`NB`/`FB`) into `native-born`/`foreign-born`.
6. Rename `OBS_VALUE` to `unemp_rate`.
7. Keep native-born adults and all foreign-born adults (`MIGRATION_AGE` = `_Z` or `_T`), dropping the age-at-arrival subgroups that would otherwise count foreign-born rows three times; keep only the cleaned variables.
8. Assign each country to a region.

---

## Rendered Output

PDF files are excluded from the repository by `scripts/.gitignore`. Render the `.qmd` files locally to produce them.

---

## Citation

Full references, including R packages, are in `references.bib` and are listed at the end of the rendered data story.
