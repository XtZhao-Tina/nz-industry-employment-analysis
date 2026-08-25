# Methodology

## 1. Data Source

This project uses the [Stats NZ Business Employment Data: March 2026 quarter](https://www.stats.govt.nz/information-releases/business-employment-data-march-2026-quarter/). The dataset provides quarterly filled-job and earnings series at national and industry levels.

The machine-readable dataset labels the earnings measure as `Total earnings`. The Stats NZ release describes the same concept as gross earnings: the amount paid to employees in the reference quarter, before tax and excluding specified payments such as retirement and redundancy payments. The dashboard uses **Total Earnings** to match the dataset label.

## 2. Analysis Scope

| Item | Scope |
|---|---|
| Geography | New Zealand |
| Frequency | Quarterly |
| Full time series | June 2011–March 2026 |
| Industry comparison period | March 2024–March 2026 |
| Employment measure | Filled jobs |
| Earnings measure | Rolling four-quarter total earnings |

March 2024 is used as the industry-comparison baseline because the national employment series reached its recent high point in early 2024. March 2026 is the latest quarter in the source data.

## 3. Data Preparation

The source data was prepared in Power Query as follows:

1. Imported the Stats NZ machine-readable data and reviewed column quality, distributions, and missing values.
2. Renamed source columns to make the model easier to understand.
3. Converted the source period into `QuarterEndDate`.
4. Retained `Adjustment` so that Actual, Seasonally adjusted, and Trend series remained distinguishable.
5. Separated national observations from industry-level observations.
6. Stored earnings values as Decimal Number to preserve the precision supplied by Stats NZ.
7. Applied the published magnitude to each observation using `Value × 10^Magnitude`.
8. Created date and industry dimension tables.

## 4. Data Model

The semantic model follows a star-schema design:

- `DIM_Date` — calendar, quarter labels, and chronological sorting fields.
- `DIM_Industry` — one row per industry.
- `FACT_IndustryTotal` — national employment and earnings observations.
- `FACT_IndustryEmployment` — industry-level employment and earnings observations.
- `Measures_Table` — dedicated home table for report measures.

`DIM_Date` filters both fact tables through `QuarterEndDate`. `DIM_Industry` filters the industry-level fact table.

## 5. Dashboard Metric Definitions

The definitions below follow the order in which the metrics appear on the three report pages.

### Page 1 — National Employment Overview

| Dashboard metric | Definition |
|---|---|
| **Latest Filled Jobs** | The number of filled jobs in the latest quarter, taken from the Actual series. The dashboard displays March 2026. A filled job represents an employer–employee relationship recorded in the source data; it is a count of jobs, not a count of unique people. |
| **Actual YoY** | The percentage change in Actual filled jobs between the latest quarter and the same quarter one year earlier: `(March 2026 − March 2025) ÷ March 2025`. |
| **Seasonally adjusted QoQ** | The percentage change in seasonally adjusted filled jobs between the latest quarter and the immediately preceding quarter: `(March 2026 − December 2025) ÷ December 2025`. |
| **Actual filled jobs** | The published filled-job estimates before seasonal adjustment. These values retain recurring seasonal patterns. |
| **Trend filled jobs** | A smoothed series that highlights the underlying direction of filled jobs by reducing short-term irregular movements. |

### Page 2 — Industry Drivers

| Dashboard metric | Definition |
|---|---|
| **Net Job Change** | The national change in Actual filled jobs from March 2024 to March 2026: `March 2026 jobs − March 2024 jobs`. |
| **Jobs Lost in Declining Industries** | The absolute sum of job reductions across industries whose March 2024–March 2026 change is below zero. The card is displayed as a positive magnitude so it can be compared directly with job gains. |
| **Jobs Added in Growing Industries** | The sum of job increases across industries whose March 2024–March 2026 change is above zero. |
| **Industry Job Change Since March 2024** | The difference between each industry's Actual filled jobs in March 2026 and March 2024. Negative values identify industries contributing to the decline; positive values identify industries offsetting it. |

The three headline values reconcile as:

```text
Jobs added in growing industries − Jobs lost in declining industries
= Net job change
```

### Page 3 — Jobs and Earnings

| Dashboard metric | Definition |
|---|---|
| **Filled Jobs Change** | The percentage change in national Actual filled jobs from March 2024 to March 2026. |
| **Rolling 4Q Total Earnings Change** | The percentage change between the sum of total earnings for the four quarters ending March 2024 and the sum for the four quarters ending March 2026. |
| **Industries: Jobs Down, Earnings Up** | The number of industries with a negative filled-job change and a positive rolling four-quarter total-earnings change over the March 2024–March 2026 comparison period. |
| **Jobs and Total Earnings Change by Industry** | Each point represents one industry. Its horizontal position shows filled-job percentage change, and its vertical position shows rolling four-quarter total-earnings percentage change. |

Rolling four-quarter total earnings are calculated as the current quarter plus the previous three quarters. This produces a year-ended measure and reduces volatility caused by differences in payroll timing between individual quarters.

## 6. Why Different Adjustments Are Used

- **Actual** is used for March-to-March comparisons because the same quarter is compared across years. This preserves the reported level while limiting the influence of recurring seasonal differences.
- **Seasonally adjusted** is used for quarter-to-quarter momentum because recurring seasonal patterns have been removed from the comparison.
- **Trend** is used in the long-term chart to make the underlying employment direction easier to see.

These are alternative representations of the same underlying employment activity. They must not be added together.

## 7. Interpretation and Limitations

- Total earnings are nominal and are not adjusted for inflation.
- Higher total earnings can reflect changes in pay rates, paid hours, bonuses, payroll timing, or workforce composition; the dataset does not isolate these effects.
- Filled jobs count jobs rather than unique workers, so a person with multiple jobs may be counted more than once.
- The dashboard identifies patterns and associations, not causal relationships.
- Results reflect the March 2026 release and may change if Stats NZ revises the series.


