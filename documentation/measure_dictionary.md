# Measure Dictionary

This document is the final working reference for the core DAX measures used in the **New Zealand Industry Employment & Earnings Analysis** Power BI report. It links every dashboard metric to its business meaning, report location, dependencies, format, and DAX logic.

> **Verification note:** The measure names, display folders, report outputs, and the two base Total Earnings expressions were checked against the current Power BI screenshots. The remaining expressions were reconstructed from the established measure dependencies and validated against the displayed results. Because the PBIX semantic model could not be queried automatically in the current Windows session, compare the reconstructed DAX with Power BI before treating the text as a byte-for-byte export.

## 1. Conventions

| Term | Definition |
|---|---|
| Actual | Published values before seasonal adjustment. |
| SA | Seasonally adjusted values. |
| Trend | Smoothed values showing the underlying direction. |
| YoY | Comparison with the same quarter one year earlier. |
| QoQ | Comparison with the immediately preceding quarter. |
| Rolling 4Q | The current quarter plus the previous three quarters. |
| Job change | Filled jobs in the later period minus filled jobs in the earlier period. |
| Total earnings change | Percentage change in rolling four-quarter total earnings. |

Actual, seasonally adjusted, and trend values are alternative versions of the same series. They must not be added together.

### Recommended number formats

| Measure type | Format string or visual setting |
|---|---|
| Job level | `#,0` or visual display units in millions. |
| Job change | `+#,0;-#,0;0` or visual display units in thousands. |
| Percentage change | `+0.0%;-0.0%;0.0%` |
| Total earnings | `NZ$#,0;-NZ$#,0;NZ$0` or visual display units in billions. |
| Quarter label | `MMMM yyyy` |
| Count | `0` |

## 2. Verification Status

| Status | Meaning |
|---|---|
| Confirmed | The expression was visible in a supplied Power BI screenshot. |
| Reconstructed | The expression was rebuilt from the confirmed measure names, dependencies, and report results. Confirm the exact text in Power BI. |
| Output validated | The measure result was visible on a dashboard or QA visual and is listed in Section 9. |

## 3. Display Folder: `02 Date Context`

| Measure | Business definition | Format | Used on | Status |
|---|---|---|---|---|
| `Latest Employment Quarter` | Latest quarter containing national Actual filled-job data. | `MMMM yyyy` | Page 1 context and QA | Reconstructed; output validated |

## 4. Display Folder: `10 Employment - National`

| Measure | Business definition | Format | Used on | Status |
|---|---|---|---|---|
| `Latest NZ Filled Jobs (Actual)` | National Actual filled jobs in the latest available employment quarter. | `0.00M` in the card | Page 1 card | Reconstructed; output validated |
| `Latest NZ Filled Jobs (SA)` | National seasonally adjusted filled jobs in the latest available employment quarter. | `#,0` | Supporting measure / QA | Reconstructed; output validated |
| `NZ Filled Jobs (Actual)` | National filled jobs from the Actual series in the current date context. | `#,0` | Page 1 line chart and base measure | Reconstructed; output validated |
| `NZ Filled Jobs (Actual) YoY %` | Percentage change in Actual filled jobs from the same quarter one year earlier. | `+0.0%;-0.0%;0.0%` | Page 1 card | Reconstructed; output validated |
| `NZ Filled Jobs (Actual) YoY Change` | Absolute change in Actual filled jobs from the same quarter one year earlier. | `+#,0;-#,0;0` | Tooltip / QA | Reconstructed; output validated |
| `NZ Filled Jobs (SA)` | National filled jobs from the seasonally adjusted series in the current date context. | `#,0` | QoQ base measure / QA | Reconstructed; output validated |
| `NZ Filled Jobs (SA) QoQ %` | Percentage change in seasonally adjusted filled jobs from the immediately preceding quarter. | `+0.0%;-0.0%;0.0%` | Page 1 card | Reconstructed; output validated |
| `NZ Filled Jobs (SA) QoQ Change` | Absolute change in seasonally adjusted filled jobs from the immediately preceding quarter. | `+#,0;-#,0;0` | Tooltip / QA | Reconstructed; output validated |
| `NZ Filled Jobs (Trend)` | National filled jobs from the Trend series in the current date context. | `#,0` | Page 1 line chart | Reconstructed |
| `Prior-Quarter NZ Filled Jobs (SA)` | Seasonally adjusted filled jobs three months before the current quarter. | `#,0` | QoQ denominator / QA | Reconstructed; output validated |
| `Prior-Year NZ Filled Jobs (Actual)` | Actual filled jobs twelve months before the current quarter. | `#,0` | YoY denominator / QA | Reconstructed; output validated |

## 5. Display Folder: `20 Employment - Industry`

| Measure | Business definition | Format | Used on | Status |
|---|---|---|---|---|
| `Industry Filled Jobs (Actual)` | Actual filled jobs for the industry or group of industries in the current filter context. | `#,0` | Base industry measure | Reconstructed; output validated |
| `Industry Jobs Mar 2024` | Industry Actual filled jobs at 31 March 2024. | `#,0` | Page 2 tooltip and comparison | Reconstructed; output validated |
| `Industry Jobs Mar 2025` | Industry Actual filled jobs at 31 March 2025. | `#,0` | Page 2 QA and pattern classification | Reconstructed; output validated |
| `Industry Jobs Mar 2026` | Industry Actual filled jobs at 31 March 2026. | `#,0` | Page 2 tooltip and comparison | Reconstructed; output validated |

## 6. Display Folder: `30 Earnings`

| Measure | Business definition | Format | Used on | Status |
|---|---|---|---|---|
| `Industries with Jobs Down and Earnings Up` | Count of industries with a negative filled-job change and a positive rolling four-quarter total-earnings change from March 2024 to March 2026. | `0` | Page 3 card | Reconstructed; output validated |
| `Industry Total Earnings (Actual)` | Total earnings for the selected industry and quarter from the Actual series. | `NZ$#,0` | Base industry earnings measure | Confirmed; output validated |
| `Industry Total Earnings (Actual) Rolling 4Q` | Industry total earnings across the current quarter and previous three quarters. | `NZ$#,0` | Rolling earnings base measure | Reconstructed; output validated |
| `Industry Total Earnings Rolling 4Q Change % 2024 to 2026` | Percentage change between the four-quarter earnings totals ending March 2024 and March 2026. | `+0.0%;-0.0%;0.0%` | Page 3 scatter-chart Y-axis and card total | Reconstructed; output validated |
| `Industry Total Earnings Rolling 4Q Mar 2024` | Industry rolling four-quarter total earnings for the four quarters ending March 2024. | `NZ$#,0` | Page 3 comparison / QA | Reconstructed; output validated |
| `Industry Total Earnings Rolling 4Q Mar 2026` | Industry rolling four-quarter total earnings for the four quarters ending March 2026. | `NZ$#,0` | Page 3 comparison / QA | Reconstructed; output validated |
| `Latest NZ Total Earnings Rolling 4Q` | National rolling four-quarter total earnings in the latest available earnings quarter. | `NZ$0.00bn` in a card | Supporting measure / QA | Reconstructed |
| `NZ Total Earnings (Actual)` | National total earnings for the current quarter from the Actual series. | `NZ$#,0` | National earnings base measure | Confirmed |
| `NZ Total Earnings (Actual) Rolling 4Q` | National total earnings across the current quarter and previous three quarters. | `NZ$#,0` | Supporting national analysis / QA | Reconstructed |
| `NZ Total Earnings Rolling 4Q YoY %` | Percentage change in national rolling four-quarter total earnings from one year earlier. | `+0.0%;-0.0%;0.0%` | Supporting analysis / QA | Reconstructed |
| `NZ Total Earnings Rolling 4Q YoY Change` | Absolute change in national rolling four-quarter total earnings from one year earlier. | `NZ$+#,0;NZ$-#,0;NZ$0` | Supporting analysis / QA | Reconstructed |
| `Prior-Year NZ Total Earnings Rolling 4Q` | National rolling four-quarter total earnings twelve months before the current quarter. | `NZ$#,0` | YoY denominator / QA | Reconstructed |

## 7. Display Folder: `40 Comparison`

| Measure | Business definition | Format | Used on | Status |
|---|---|---|---|---|
| `Industry Change Pattern` | Classifies each industry's employment path across March 2024–March 2025 and March 2025–March 2026. | Text | QA for Page 2 | Reconstructed; output validated |
| `Industry Gross Job Gains 2024 to 2026` | Sum of positive industry job changes before netting them against losses. | `#,0` | Page 2 card | Reconstructed; output validated |
| `Industry Gross Job Looes 2024 to 2026` | Positive magnitude of all negative industry job changes before netting them against gains. | `#,0` | Page 2 card | Reconstructed; output validated |
| `Industry Job Change % 2024 to 2026` | Percentage change in industry Actual filled jobs from March 2024 to March 2026. | `+0.0%;-0.0%;0.0%` | Page 3 scatter-chart X-axis and card total | Reconstructed; output validated |
| `Industry Job Change 2024 to 2025` | Absolute industry job change from March 2024 to March 2025. | `+#,0;-#,0;0` | Page 2 tooltip / QA | Reconstructed; output validated |
| `Industry Job Change 2024 to 2026` | Absolute industry job change from March 2024 to March 2026. | `+#,0;-#,0;0` | Page 2 diverging bar chart and net-change card | Reconstructed; output validated |
| `Industry Job Change 2025 to 2026` | Absolute industry job change from March 2025 to March 2026. | `+#,0;-#,0;0` | Page 2 tooltip / QA | Reconstructed; output validated |
| `Jobs Down Earnings Up Marker Color` | Returns a highlight colour for industries with falling jobs and rising rolling four-quarter earnings; otherwise returns the default marker colour. | Hex colour text | Page 3 scatter-chart conditional formatting | Reconstructed; verify the two hex values |

> **Model naming issue:** `Industry Gross Job Looes 2024 to 2026` contains a spelling error. The current dictionary preserves the model name so the dependency references remain valid. Recommended final name: `Industry Gross Job Losses 2024 to 2026`.

## 8. Report Page Measure Map

This section shows exactly where the DAX formulas belong. The formulas themselves are in Section 10.

### Page 1 — `01 Overview`

| Visual | Field / role | Measure |
|---|---|---|
| Latest Filled Jobs card | Callout value | `Latest NZ Filled Jobs (Actual)` |
| Actual YoY card | Callout value | `NZ Filled Jobs (Actual) YoY %` |
| Seasonally adjusted QoQ card | Callout value | `NZ Filled Jobs (SA) QoQ %` |
| Filled Jobs: Actual vs Trend line chart | X-axis | `DIM_Date[Date]` |
| Filled Jobs: Actual vs Trend line chart | Y-axis series 1 | `NZ Filled Jobs (Actual)` |
| Filled Jobs: Actual vs Trend line chart | Y-axis series 2 | `NZ Filled Jobs (Trend)` |
| QA / tooltip | Supporting values | `Latest Employment Quarter`, `Prior-Year NZ Filled Jobs (Actual)`, `NZ Filled Jobs (Actual) YoY Change`, `Latest NZ Filled Jobs (SA)`, `Prior-Quarter NZ Filled Jobs (SA)`, `NZ Filled Jobs (SA) QoQ Change` |

### Page 2 — `02 Industry Drivers`

| Visual | Field / role | Measure |
|---|---|---|
| Net Job Change card | Callout value | `Industry Job Change 2024 to 2026` |
| Jobs Lost in Declining Industries card | Callout value | `Industry Gross Job Looes 2024 to 2026` |
| Jobs Added in Growing Industries card | Callout value | `Industry Gross Job Gains 2024 to 2026` |
| Industry Job Change Since March 2024 bar chart | Y-axis | `DIM_Industry[Industry]` |
| Industry Job Change Since March 2024 bar chart | X-axis | `Industry Job Change 2024 to 2026` |
| Bar colour rules | Based on | `Industry Job Change 2024 to 2026` |
| Tooltip / QA | Supporting values | `Industry Jobs Mar 2024`, `Industry Jobs Mar 2025`, `Industry Jobs Mar 2026`, `Industry Job Change 2024 to 2025`, `Industry Job Change 2025 to 2026`, `Industry Job Change % 2024 to 2026`, `Industry Change Pattern` |

Page 2 reconciliation:

```text
Jobs Added in Growing Industries − Jobs Lost in Declining Industries
= Net Job Change

18.7K − 60.5K = -41.8K
```

### Page 3 — `03 Jobs & Earnings`

| Visual | Field / role | Measure |
|---|---|---|
| Filled Jobs Change card | Callout value | `Industry Job Change % 2024 to 2026` evaluated at total context |
| Rolling 4Q Total Earnings Change card | Callout value | `Industry Total Earnings Rolling 4Q Change % 2024 to 2026` evaluated at total context |
| Industries: Jobs Down, Earnings Up card | Callout value | `Industries with Jobs Down and Earnings Up` |
| Jobs and Total Earnings Change by Industry scatter chart | Details | `DIM_Industry[Industry]` |
| Scatter chart | X-axis | `Industry Job Change % 2024 to 2026` |
| Scatter chart | Y-axis | `Industry Total Earnings Rolling 4Q Change % 2024 to 2026` |
| Scatter chart marker colour | Conditional formatting / field value | `Jobs Down Earnings Up Marker Color` |
| Scatter chart tooltip | Supporting values | `Industry Jobs Mar 2024`, `Industry Jobs Mar 2026`, `Industry Total Earnings Rolling 4Q Mar 2024`, `Industry Total Earnings Rolling 4Q Mar 2026` |

The two zero reference lines divide the scatter chart into four interpretation quadrants:

| Jobs change | Earnings change | Interpretation |
|---|---|---|
| Positive | Positive | Jobs and earnings both increased. |
| Negative | Positive | Jobs decreased while total earnings increased. |
| Negative | Negative | Jobs and earnings both decreased. |
| Positive | Negative | Jobs increased while total earnings decreased. |

## 9. Validated Outputs

Use these values to check the measures after copying or editing DAX.

| Check | Expected result |
|---|---:|
| Latest Employment Quarter | March 2026 |
| Latest NZ Filled Jobs (Actual) | 2,261,879 |
| Prior-Year NZ Filled Jobs (Actual) | 2,264,590 |
| NZ Filled Jobs (Actual) YoY Change | -2,711 |
| NZ Filled Jobs (Actual) YoY % | approximately -0.1% |
| Latest NZ Filled Jobs (SA) | 2,260,200 |
| Prior-Quarter NZ Filled Jobs (SA) | 2,257,749 |
| NZ Filled Jobs (SA) QoQ Change | +2,451 |
| NZ Filled Jobs (SA) QoQ % | approximately +0.1% |
| Industry total — Jobs Mar 2024 | 2,303,659 |
| Industry total — Jobs Mar 2025 | 2,264,591 |
| Industry total — Jobs Mar 2026 | 2,261,879 |
| Industry total — Job Change 2024 to 2025 | -39,068 |
| Industry total — Job Change 2025 to 2026 | -2,712 |
| Industry total — Job Change 2024 to 2026 | -41,780 |
| Industry total — Job Change % 2024 to 2026 | approximately -1.8% |
| Gross job losses across declining industries | approximately 60.5K |
| Gross job gains across growing industries | approximately 18.7K |
| Industry total — Rolling 4Q Total Earnings Mar 2024 | 173,981,833,166 |
| Industry total — Rolling 4Q Total Earnings Mar 2026 | 182,840,836,400 |
| Industry total — Rolling 4Q Total Earnings Change % | approximately +5.1% |
| Industries with Jobs Down and Earnings Up | 8 |

> The national Actual series reports 2,264,590 jobs for March 2025, while summing the industry series gives 2,264,591. This one-job difference comes from using two different published fact tables and should not be forced to zero by changing a measure.

## 10. Complete DAX Reference

### 10.1 Date Context

#### `Latest Employment Quarter`

Depends on: `FACT_IndustryTotal`.

```DAX
Latest Employment Quarter =
VAR LatestQuarter =
    CALCULATE(
        MAX(FACT_IndustryTotal[QuarterEndDate]),
        REMOVEFILTERS(DIM_Date),
        FACT_IndustryTotal[Measure] = "Filled jobs",
        FACT_IndustryTotal[Adjustment] = "Actual"
    )
RETURN
    FORMAT(LatestQuarter, "MMMM yyyy")
```

### 10.2 National Employment

#### `NZ Filled Jobs (Actual)`

Depends on: none.

```DAX
NZ Filled Jobs (Actual) =
CALCULATE(
    SUMX(
        FACT_IndustryTotal,
        FACT_IndustryTotal[Value]
            * POWER(10, FACT_IndustryTotal[Magnitude])
    ),
    FACT_IndustryTotal[Measure] = "Filled jobs",
    FACT_IndustryTotal[Adjustment] = "Actual"
)
```

#### `NZ Filled Jobs (SA)`

Depends on: none.

```DAX
NZ Filled Jobs (SA) =
CALCULATE(
    SUMX(
        FACT_IndustryTotal,
        FACT_IndustryTotal[Value]
            * POWER(10, FACT_IndustryTotal[Magnitude])
    ),
    FACT_IndustryTotal[Measure] = "Filled jobs",
    FACT_IndustryTotal[Adjustment] = "Seasonally adjusted"
)
```

#### `NZ Filled Jobs (Trend)`

Depends on: none.

```DAX
NZ Filled Jobs (Trend) =
CALCULATE(
    SUMX(
        FACT_IndustryTotal,
        FACT_IndustryTotal[Value]
            * POWER(10, FACT_IndustryTotal[Magnitude])
    ),
    FACT_IndustryTotal[Measure] = "Filled jobs",
    FACT_IndustryTotal[Adjustment] = "Trend"
)
```

#### `Latest NZ Filled Jobs (Actual)`

Depends on: `NZ Filled Jobs (Actual)`.

```DAX
Latest NZ Filled Jobs (Actual) =
VAR LatestQuarter =
    CALCULATE(
        MAX(FACT_IndustryTotal[QuarterEndDate]),
        REMOVEFILTERS(DIM_Date),
        FACT_IndustryTotal[Measure] = "Filled jobs",
        FACT_IndustryTotal[Adjustment] = "Actual"
    )
RETURN
    CALCULATE(
        [NZ Filled Jobs (Actual)],
        REMOVEFILTERS(DIM_Date),
        DIM_Date[Date] = LatestQuarter
    )
```

#### `Latest NZ Filled Jobs (SA)`

Depends on: `NZ Filled Jobs (SA)`.

```DAX
Latest NZ Filled Jobs (SA) =
VAR LatestQuarter =
    CALCULATE(
        MAX(FACT_IndustryTotal[QuarterEndDate]),
        REMOVEFILTERS(DIM_Date),
        FACT_IndustryTotal[Measure] = "Filled jobs",
        FACT_IndustryTotal[Adjustment] = "Seasonally adjusted"
    )
RETURN
    CALCULATE(
        [NZ Filled Jobs (SA)],
        REMOVEFILTERS(DIM_Date),
        DIM_Date[Date] = LatestQuarter
    )
```

#### `Prior-Year NZ Filled Jobs (Actual)`

Depends on: `NZ Filled Jobs (Actual)`.

```DAX
Prior-Year NZ Filled Jobs (Actual) =
VAR LatestQuarter =
    CALCULATE(
        MAX(FACT_IndustryTotal[QuarterEndDate]),
        REMOVEFILTERS(DIM_Date),
        FACT_IndustryTotal[Measure] = "Filled jobs",
        FACT_IndustryTotal[Adjustment] = "Actual"
    )
VAR PriorYearQuarter = EDATE(LatestQuarter, -12)
RETURN
    CALCULATE(
        [NZ Filled Jobs (Actual)],
        REMOVEFILTERS(DIM_Date),
        DIM_Date[Date] = PriorYearQuarter
    )
```

#### `NZ Filled Jobs (Actual) YoY Change`

Depends on: `Latest NZ Filled Jobs (Actual)`, `Prior-Year NZ Filled Jobs (Actual)`.

```DAX
NZ Filled Jobs (Actual) YoY Change =
    [Latest NZ Filled Jobs (Actual)]
        - [Prior-Year NZ Filled Jobs (Actual)]
```

#### `NZ Filled Jobs (Actual) YoY %`

Depends on: `NZ Filled Jobs (Actual) YoY Change`, `Prior-Year NZ Filled Jobs (Actual)`.

```DAX
NZ Filled Jobs (Actual) YoY % =
DIVIDE(
    [NZ Filled Jobs (Actual) YoY Change],
    [Prior-Year NZ Filled Jobs (Actual)]
)
```

#### `Prior-Quarter NZ Filled Jobs (SA)`

Depends on: `NZ Filled Jobs (SA)`.

```DAX
Prior-Quarter NZ Filled Jobs (SA) =
VAR LatestQuarter =
    CALCULATE(
        MAX(FACT_IndustryTotal[QuarterEndDate]),
        REMOVEFILTERS(DIM_Date),
        FACT_IndustryTotal[Measure] = "Filled jobs",
        FACT_IndustryTotal[Adjustment] = "Seasonally adjusted"
    )
VAR PriorQuarter = EDATE(LatestQuarter, -3)
RETURN
    CALCULATE(
        [NZ Filled Jobs (SA)],
        REMOVEFILTERS(DIM_Date),
        DIM_Date[Date] = PriorQuarter
    )
```

#### `NZ Filled Jobs (SA) QoQ Change`

Depends on: `Latest NZ Filled Jobs (SA)`, `Prior-Quarter NZ Filled Jobs (SA)`.

```DAX
NZ Filled Jobs (SA) QoQ Change =
    [Latest NZ Filled Jobs (SA)]
        - [Prior-Quarter NZ Filled Jobs (SA)]
```

#### `NZ Filled Jobs (SA) QoQ %`

Depends on: `NZ Filled Jobs (SA) QoQ Change`, `Prior-Quarter NZ Filled Jobs (SA)`.

```DAX
NZ Filled Jobs (SA) QoQ % =
DIVIDE(
    [NZ Filled Jobs (SA) QoQ Change],
    [Prior-Quarter NZ Filled Jobs (SA)]
)
```

> For the Page 1 cards, make sure the visual evaluates the YoY and QoQ measures at March 2026. If a card unexpectedly uses another date, add a page-level latest-quarter filter or wrap the comparison in the same latest-quarter logic used by the two `Latest` measures.

### 10.3 Industry Employment

#### `Industry Filled Jobs (Actual)`

Depends on: none.

```DAX
Industry Filled Jobs (Actual) =
CALCULATE(
    SUMX(
        FACT_IndustryEmployment,
        FACT_IndustryEmployment[Value]
            * POWER(10, FACT_IndustryEmployment[Magnitude])
    ),
    FACT_IndustryEmployment[Measure] = "Filled jobs",
    FACT_IndustryEmployment[Adjustment] = "Actual"
)
```

#### `Industry Jobs Mar 2024`

Depends on: `Industry Filled Jobs (Actual)`.

```DAX
Industry Jobs Mar 2024 =
CALCULATE(
    [Industry Filled Jobs (Actual)],
    REMOVEFILTERS(DIM_Date),
    DIM_Date[Date] = DATE(2024, 3, 31)
)
```

#### `Industry Jobs Mar 2025`

Depends on: `Industry Filled Jobs (Actual)`.

```DAX
Industry Jobs Mar 2025 =
CALCULATE(
    [Industry Filled Jobs (Actual)],
    REMOVEFILTERS(DIM_Date),
    DIM_Date[Date] = DATE(2025, 3, 31)
)
```

#### `Industry Jobs Mar 2026`

Depends on: `Industry Filled Jobs (Actual)`.

```DAX
Industry Jobs Mar 2026 =
CALCULATE(
    [Industry Filled Jobs (Actual)],
    REMOVEFILTERS(DIM_Date),
    DIM_Date[Date] = DATE(2026, 3, 31)
)
```

### 10.4 Industry Comparison

#### `Industry Job Change 2024 to 2025`

Depends on: `Industry Jobs Mar 2024`, `Industry Jobs Mar 2025`.

```DAX
Industry Job Change 2024 to 2025 =
    [Industry Jobs Mar 2025]
        - [Industry Jobs Mar 2024]
```

#### `Industry Job Change 2025 to 2026`

Depends on: `Industry Jobs Mar 2025`, `Industry Jobs Mar 2026`.

```DAX
Industry Job Change 2025 to 2026 =
    [Industry Jobs Mar 2026]
        - [Industry Jobs Mar 2025]
```

#### `Industry Job Change 2024 to 2026`

Depends on: `Industry Jobs Mar 2024`, `Industry Jobs Mar 2026`.

```DAX
Industry Job Change 2024 to 2026 =
    [Industry Jobs Mar 2026]
        - [Industry Jobs Mar 2024]
```

#### `Industry Job Change % 2024 to 2026`

Depends on: `Industry Job Change 2024 to 2026`, `Industry Jobs Mar 2024`.

```DAX
Industry Job Change % 2024 to 2026 =
DIVIDE(
    [Industry Job Change 2024 to 2026],
    [Industry Jobs Mar 2024]
)
```

#### `Industry Gross Job Gains 2024 to 2026`

Depends on: `Industry Job Change 2024 to 2026`.

```DAX
Industry Gross Job Gains 2024 to 2026 =
SUMX(
    VALUES(DIM_Industry[Industry]),
    VAR JobChange = [Industry Job Change 2024 to 2026]
    RETURN
        IF(JobChange > 0, JobChange, 0)
)
```

#### `Industry Gross Job Looes 2024 to 2026`

Depends on: `Industry Job Change 2024 to 2026`.

```DAX
Industry Gross Job Looes 2024 to 2026 =
SUMX(
    VALUES(DIM_Industry[Industry]),
    VAR JobChange = [Industry Job Change 2024 to 2026]
    RETURN
        IF(JobChange < 0, -JobChange, 0)
)
```

#### `Industry Change Pattern`

Depends on: `Industry Job Change 2024 to 2025`, `Industry Job Change 2025 to 2026`.

```DAX
Industry Change Pattern =
VAR Change2024To2025 = [Industry Job Change 2024 to 2025]
VAR Change2025To2026 = [Industry Job Change 2025 to 2026]
RETURN
    SWITCH(
        TRUE(),
        ISBLANK(Change2024To2025)
            || ISBLANK(Change2025To2026), BLANK(),
        Change2024To2025 < 0
            && Change2025To2026 < 0, "Persistent decline",
        Change2024To2025 < 0
            && Change2025To2026 >= 0, "Partial recovery",
        Change2024To2025 >= 0
            && Change2025To2026 < 0, "Recent decline",
        Change2024To2025 >= 0
            && Change2025To2026 >= 0, "Persistent growth"
    )
```

### 10.5 Total Earnings

#### `Industry Total Earnings (Actual)`

Depends on: none. **Confirmed from Power BI screenshot.**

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

#### `Industry Total Earnings (Actual) Rolling 4Q`

Depends on: `Industry Total Earnings (Actual)`.

```DAX
Industry Total Earnings (Actual) Rolling 4Q =
VAR CurrentQuarter = MAX(DIM_Date[Date])
RETURN
    CALCULATE(
        [Industry Total Earnings (Actual)],
        DATESINPERIOD(
            DIM_Date[Date],
            CurrentQuarter,
            -12,
            MONTH
        )
    )
```

#### `Industry Total Earnings Rolling 4Q Mar 2024`

Depends on: `Industry Total Earnings (Actual) Rolling 4Q`.

```DAX
Industry Total Earnings Rolling 4Q Mar 2024 =
CALCULATE(
    [Industry Total Earnings (Actual) Rolling 4Q],
    REMOVEFILTERS(DIM_Date),
    DIM_Date[Date] = DATE(2024, 3, 31)
)
```

#### `Industry Total Earnings Rolling 4Q Mar 2026`

Depends on: `Industry Total Earnings (Actual) Rolling 4Q`.

```DAX
Industry Total Earnings Rolling 4Q Mar 2026 =
CALCULATE(
    [Industry Total Earnings (Actual) Rolling 4Q],
    REMOVEFILTERS(DIM_Date),
    DIM_Date[Date] = DATE(2026, 3, 31)
)
```

#### `Industry Total Earnings Rolling 4Q Change % 2024 to 2026`

Depends on: `Industry Total Earnings Rolling 4Q Mar 2024`, `Industry Total Earnings Rolling 4Q Mar 2026`.

```DAX
Industry Total Earnings Rolling 4Q Change % 2024 to 2026 =
DIVIDE(
    [Industry Total Earnings Rolling 4Q Mar 2026]
        - [Industry Total Earnings Rolling 4Q Mar 2024],
    [Industry Total Earnings Rolling 4Q Mar 2024]
)
```

#### `NZ Total Earnings (Actual)`

Depends on: none. **Confirmed from Power BI screenshot.**

```DAX
NZ Total Earnings (Actual) =
CALCULATE(
    SUMX(
        FACT_IndustryTotal,
        FACT_IndustryTotal[Value]
            * POWER(10, FACT_IndustryTotal[Magnitude])
    ),
    FACT_IndustryTotal[Measure] = "Total earnings",
    FACT_IndustryTotal[Adjustment] = "Actual"
)
```

#### `NZ Total Earnings (Actual) Rolling 4Q`

Depends on: `NZ Total Earnings (Actual)`.

```DAX
NZ Total Earnings (Actual) Rolling 4Q =
VAR CurrentQuarter = MAX(DIM_Date[Date])
RETURN
    CALCULATE(
        [NZ Total Earnings (Actual)],
        DATESINPERIOD(
            DIM_Date[Date],
            CurrentQuarter,
            -12,
            MONTH
        )
    )
```

#### `Latest NZ Total Earnings Rolling 4Q`

Depends on: `NZ Total Earnings (Actual) Rolling 4Q`.

```DAX
Latest NZ Total Earnings Rolling 4Q =
VAR LatestQuarter =
    CALCULATE(
        MAX(FACT_IndustryTotal[QuarterEndDate]),
        REMOVEFILTERS(DIM_Date),
        FACT_IndustryTotal[Measure] = "Total earnings",
        FACT_IndustryTotal[Adjustment] = "Actual"
    )
RETURN
    CALCULATE(
        [NZ Total Earnings (Actual) Rolling 4Q],
        REMOVEFILTERS(DIM_Date),
        DIM_Date[Date] = LatestQuarter
    )
```

#### `Prior-Year NZ Total Earnings Rolling 4Q`

Depends on: `NZ Total Earnings (Actual) Rolling 4Q`.

```DAX
Prior-Year NZ Total Earnings Rolling 4Q =
VAR LatestQuarter =
    CALCULATE(
        MAX(FACT_IndustryTotal[QuarterEndDate]),
        REMOVEFILTERS(DIM_Date),
        FACT_IndustryTotal[Measure] = "Total earnings",
        FACT_IndustryTotal[Adjustment] = "Actual"
    )
VAR PriorYearQuarter = EDATE(LatestQuarter, -12)
RETURN
    CALCULATE(
        [NZ Total Earnings (Actual) Rolling 4Q],
        REMOVEFILTERS(DIM_Date),
        DIM_Date[Date] = PriorYearQuarter
    )
```

#### `NZ Total Earnings Rolling 4Q YoY Change`

Depends on: `Latest NZ Total Earnings Rolling 4Q`, `Prior-Year NZ Total Earnings Rolling 4Q`.

```DAX
NZ Total Earnings Rolling 4Q YoY Change =
    [Latest NZ Total Earnings Rolling 4Q]
        - [Prior-Year NZ Total Earnings Rolling 4Q]
```

#### `NZ Total Earnings Rolling 4Q YoY %`

Depends on: `NZ Total Earnings Rolling 4Q YoY Change`, `Prior-Year NZ Total Earnings Rolling 4Q`.

```DAX
NZ Total Earnings Rolling 4Q YoY % =
DIVIDE(
    [NZ Total Earnings Rolling 4Q YoY Change],
    [Prior-Year NZ Total Earnings Rolling 4Q]
)
```

### 10.6 Jobs–Earnings Comparison

#### `Industries with Jobs Down and Earnings Up`

Depends on: `Industry Job Change % 2024 to 2026`, `Industry Total Earnings Rolling 4Q Change % 2024 to 2026`.

```DAX
Industries with Jobs Down and Earnings Up =
COUNTROWS(
    FILTER(
        VALUES(DIM_Industry[Industry]),
        VAR JobChangePct = [Industry Job Change % 2024 to 2026]
        VAR EarningsChangePct =
            [Industry Total Earnings Rolling 4Q Change % 2024 to 2026]
        RETURN
            NOT ISBLANK(JobChangePct)
                && NOT ISBLANK(EarningsChangePct)
                && JobChangePct < 0
                && EarningsChangePct > 0
    )
)
```

#### `Jobs Down Earnings Up Marker Color`

Depends on: `Industry Job Change % 2024 to 2026`, `Industry Total Earnings Rolling 4Q Change % 2024 to 2026`.

```DAX
Jobs Down Earnings Up Marker Color =
VAR JobChangePct = [Industry Job Change % 2024 to 2026]
VAR EarningsChangePct =
    [Industry Total Earnings Rolling 4Q Change % 2024 to 2026]
RETURN
    IF(
        JobChangePct < 0
            && EarningsChangePct > 0,
        "#E28C62",
        "#4E77B7"
    )
```

> The marker-colour logic is correct for highlighting the upper-left quadrant. The two hex values are recommended palette values reconstructed from the report screenshots; replace them if your model currently uses different exact colours.

## 11. Dependency Order

If the measures ever need to be rebuilt, create them in this order:

1. Base measures: national and industry filled jobs; national and industry total earnings.
2. Latest- and prior-period national measures.
3. Fixed March 2024, March 2025, and March 2026 industry measures.
4. Absolute and percentage job-change measures.
5. Rolling four-quarter earnings measures and their fixed-period comparisons.
6. Gross gains, gross losses, pattern classification, quadrant count, and marker colour.

## 12. QA and Legacy Measures

- Keep active reconciliation measures in `98 QA Checks`, but do not place them on the three public report pages.
- Do not include measures from `99 Legacy - Review` in the core dictionary unless a final report visual still depends on them.
- Before deleting any legacy measure, use Power BI dependency view or Tabular Editor to confirm that no active measure or visual references it.
- After any formula change, repeat the Section 9 checks and verify the three public pages.
