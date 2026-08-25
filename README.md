# New Zealand Industry Employment & Earnings Analysis

> A Power BI portfolio project examining New Zealand's post-2024 employment slowdown, the industries that drove it, and the divergence between filled jobs and total earnings.

## Dashboard Preview

### 1. National Employment Overview

![New Zealand Employment Overview](screenshots/01%20Overview.png)

The first page establishes the national context: filled jobs increased steadily over the long term, peaked in early 2024, and then entered a period of decline and stagnation.

### 2. Industry Drivers

![Industry Drivers](screenshots/02%20Industry%20drivers.png)

The second page decomposes the national slowdown by industry and separates job losses from the gains that partially offset them.

### 3. Jobs and Earnings

![Jobs and Earnings](screenshots/03%20Jobs%20and%20Earnings.png)

The final page compares industry employment change with rolling four-quarter total earnings change to identify industries where jobs fell while earnings continued to grow.

## Project Overview

New Zealand's filled-job count rose for more than a decade before reaching a high point in early 2024. By March 2026, employment had weakened, but the decline was not evenly distributed across industries. At the same time, total earnings remained comparatively resilient.

This project uses Power BI to investigate three questions:

1. How did national employment change between June 2011 and March 2026?
2. Which industries drove or offset the employment slowdown after March 2024?
3. Did total earnings continue to grow in industries where filled jobs declined?

The dashboard follows these questions sequentially, moving from the national trend to industry decomposition and then to the jobs–earnings relationship.

## Key Findings

- The number of filled jobs in the national Actual series fell by **41.8K (-1.8%)** between March 2024 and March 2026.
- Industries in decline lost a combined **60.5K jobs**, while growing industries added **18.7K**, partially offsetting the losses.
- The largest absolute reductions came from **Construction (-16.4K)**, **Manufacturing (-10.1K)**, **Professional, Scientific and Technical Services (-8.5K)**, and **Administrative and Support Services (-7.3K)**.
- **Health Care and Social Assistance (+7.9K)** and **Education and Training (+5.1K)** provided the largest positive offsets.
- National rolling four-quarter total earnings increased by **5.1%**, despite the **1.8%** reduction in filled jobs over the comparison period.
- **Eight industries** recorded lower filled jobs but higher rolling four-quarter total earnings, showing that employment and earnings did not move uniformly.
- Construction, Administrative and Support Services, and Information Media and Telecommunications declined on both measures.

These findings describe patterns in the published data. They do not, by themselves, establish the causes of the changes.

## Data Source

The project uses the **Business Employment Data: March 2026 quarter** release from [Stats NZ](https://www.stats.govt.nz/information-releases/business-employment-data-march-2026-quarter/).

| Item | Scope |
|---|---|
| Geography | New Zealand |
| Time period | June 2011–March 2026 |
| Frequency | Quarterly |
| Employment metric | Filled jobs |
| Earnings metric | Total earnings |
| Adjustments used | Actual, seasonally adjusted, and trend |

The source series is labelled **Total earnings** in the machine-readable data. In this project, earnings values are nominal and have not been adjusted for inflation.

## Metrics and Comparison Logic

The headline metrics correspond directly to the three dashboard pages:

| Page | Metric | Calculation or meaning |
|---|---|---|
| Overview | **Latest Filled Jobs** | Actual filled jobs in March 2026, the latest quarter. |
| Overview | **Actual YoY** | Percentage change from March 2025 to March 2026 in the Actual series. |
| Overview | **Seasonally adjusted QoQ** | Percentage change from December 2025 to March 2026 after recurring seasonal patterns are removed. |
| Industry Drivers | **Net Job Change** | National Actual filled jobs in March 2026 minus March 2024. |
| Industry Drivers | **Jobs Lost / Jobs Added** | Total losses across declining industries and total gains across growing industries. |
| Jobs & Earnings | **Rolling 4Q Total Earnings Change** | Percentage change between the four-quarter earnings totals ending March 2024 and March 2026. |
| Jobs & Earnings | **Industries: Jobs Down, Earnings Up** | Count of industries with falling jobs and rising rolling four-quarter total earnings. |

The analysis uses **Actual** data for year-over-year and March-to-March comparisons, **seasonally adjusted** data for quarter-to-quarter momentum, and **Trend** data to show the long-term direction. Rolling four-quarter total earnings equal the current quarter plus the previous three quarters.

The main industry comparison runs from **March 2024 to March 2026**. March 2024 marks the recent employment high point visible in the national series, and March 2026 is the latest available quarter. March 2025 is retained in the QA measures to show how the two-year change developed.

Detailed definitions and calculation notes are available in [Methodology](documentation/methodology.md). Individual DAX measures will be documented in the [Measure Dictionary](documentation/measure_dictionary.md).

## Data Model

The Power BI model follows a star-schema structure:

- `DIM_Date` — daily calendar with quarter and sorting fields.
- `DIM_Industry` — one row per industry.
- `FACT_IndustryTotal` — national-level employment and earnings series.
- `FACT_IndustryEmployment` — industry-level employment and earnings series.
- `Measures_Table` — dedicated table for all DAX measures, organised with display folders.

Power Query is used to clean and reshape the source data. The published magnitude field is applied in DAX so that each observation is evaluated as:

```DAX
Value * POWER(10, Magnitude)
```

Earnings values are stored as decimal numbers to preserve the precision supplied in the source data.

## Selected DAX Logic

The dashboard uses reusable measures rather than implicit aggregations. Examples include:

```DAX
Industry Total Earnings (Actual) =
CALCULATE(
    SUMX(
        FACT_IndustryEmployment,
        FACT_IndustryEmployment[Value]
            * POWER(10, FACT_IndustryEmployment[Magnitude])
    ),
    FACT_IndustryEmployment[Measure] = "Total earnings",
    FACT_IndustryEmployment[Adjustment] = "Actual"
)
```

```DAX
Industry Total Earnings (Actual) Rolling 4Q =
VAR CurrentQuarter = MAX(DIM_Date[Date])
RETURN
    CALCULATE(
        [Industry Total Earnings (Actual)],
        DATESINPERIOD(DIM_Date[Date], CurrentQuarter, -12, MONTH)
    )
```

Other measures calculate fixed March 2024, March 2025, and March 2026 employment values; industry gains and losses; percentage changes; and the number of industries in the "jobs down, earnings up" quadrant.

## Tools and Skills Demonstrated

- Power BI Desktop
- Power Query for data preparation
- DAX measures and time-intelligence logic
- Star-schema data modelling
- Data validation and QA pages
- Conditional formatting and dynamic number formats
- Analytical storytelling and dashboard design

## Repository Structure

```text
NZ_Industry_Employment/
├── data/
│   └── raw/
│       ├── business-employment-data-march-2026-quarter.xlsx
│       └── machine-readable-business-employment-data-mar-2026-quarter.csv
├── documentation/
│   ├── measure_dictionary.md
│   └── methodology.md
├── powerbi/
│   └── NZ_Industry_Employment.pbix
├── screenshots/
│   ├── 01 Overview.png
│   ├── 02 Industry drivers.png
│   └── 03 Jobs and Earnings.png
└── README.md
```

## How to Use This Project

1. Download or clone the repository.
2. Open `powerbi/NZ_Industry_Employment.pbix` in Power BI Desktop.
3. If the data-source path has changed, update it in **Transform data → Data source settings**.
4. Refresh the model and review the three report pages in order.

The `.pbix` file is included so the model, Power Query transformations, DAX measures, and report interactions can be inspected directly.

## Limitations

- Total earnings are nominal, so growth may reflect inflation as well as changes in hours, pay rates, bonuses, or workforce composition.
- Filled jobs count jobs rather than unique people; one person may hold more than one job.
- The dashboard identifies associations and industry patterns, not causal effects.
- Results are based on the March 2026 quarter release and may be revised in later publications.
- The dashboard focuses on national industries and does not analyse regional, demographic, occupation, or firm-level differences.

## Attribution

Source data: Stats NZ, *Business Employment Data: March 2026 quarter*. This repository is an independent portfolio analysis and is not an official Stats NZ publication.
