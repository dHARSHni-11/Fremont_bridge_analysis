# Fremont Bridge Bicycle Counter --- Task 1 Insight Report

## 1. Objective

This report analyses hourly bicycle-crossing records from the Fremont
Bridge for **1 January 2023 to 30 November 2026**. The aim is to
describe overall traffic volume and identify yearly, seasonal,
day-of-week and time-of-day patterns.

The analysis uses the dataset's `Total` crossing column. The sidewalk
columns are retained for data-quality checks.

## 2. Data preparation and cleaning

The selected date range contains **34,320 rows and 4 columns** before
removing incomplete count records.

  ------------------------------------------------------------------------
  Data-quality check                          Result Treatment /
                                                     interpretation
  --------------------- ---------------------------- ---------------------
  Missing `Date` values                            0 No missing timestamps
                                                     were reported.

  Missing count records                           30 All three count
  in the full source                                 fields were missing
  file                                               together in these 30
                                                     records.

  Missing count records                           15 These hourly
  in the selected                                    observations have no
  period                                             recorded counts.

  Duplicate timestamps                             0 No duplicate
  in the selected                                    timestamps were
  period                                             found.

  Negative values in                               0 No negative counts
  the selected period                                were found.

  Rows before excluding                       34,320 Filtered analysis
  incomplete count                                   period.
  records                                            

  Complete hourly rows                        34,305 Used for the
  retained                                           descriptive
                                                     statistics and plots
                                                     below.
  ------------------------------------------------------------------------

The date column was converted to datetime format, and the three
crossing-count columns were converted to numeric values. The selected
period was filtered using `Date >= 2023-01-01` and `Date < 2026-12-01`.

The 15 incomplete hourly records were not replaced with zero or an
average. A missing counter reading does not prove that zero bicycles
crossed. The complete-hour dataset was created separately as
`df_hourly`, preserving `df_clean` with its missing observations.

**Important aggregation caution:** Daily totals should not be calculated
by simply summing the available hours and treating every day as
complete. A day with one or more missing hourly readings may have an
understated total. Daily analysis should flag incomplete days or use a
clearly documented completeness rule.

## 3. Overall traffic statistics

The following statistics were calculated from the 34,305 complete hourly
observations.

  Metric                                        Result
  ---------------------------------------- -----------
  Total recorded crossings                   4,048,791
  Mean crossings per recorded hour              118.02
  Median crossings per recorded hour                74
  Maximum crossings in one recorded hour           951
  Minimum crossings in one recorded hour             0
  Standard deviation                            130.92

### Interpretation

-   The mean hourly count is approximately **118 crossings**, while the
    median is **74**.
-   Since the mean is higher than the median, the hourly distribution
    appears positively skewed: some high-traffic hours pull the mean
    upward.
-   The standard deviation of **130.92** indicates substantial variation
    in hourly traffic.
-   The maximum of **951** is much higher than the mean. It should be
    checked as a possible high-traffic observation, but it should not be
    removed without evidence that it is an error.
-   A minimum of zero is a valid recorded value unless separate evidence
    shows a sensor problem.

## 4. Evidence from the EDA charts

The chart observations below are read from the screenshots of the
notebook outputs. Values described as approximate are visual estimates
from the plotted axes, not exact group-by results.

### 4.1 Average hourly crossings by year

**Evidence:** Bar chart titled *Average Hourly Bicycle Crossings by
Year*.

The chart shows a gradual increase in average hourly crossings from 2023
through 2025, followed by a visibly larger value in 2026. Approximate
plotted values are:

  Year     Approximate average hourly crossings
  ------ --------------------------------------
  2023                                      103
  2024                                      106
  2025                                      118
  2026                                      147

**Insight:** The chart suggests that average hourly bicycle traffic
increased across the displayed years.

**Qualification:** 2026 includes only January through November in this
analysis, whereas the earlier years cover full calendar years. The
comparison is therefore not based on identical calendar coverage. The
apparent 2026 increase should be verified using exact group statistics
and, ideally, a like-for-like January--November comparison for every
year before making a strong year-over-year claim.

### 4.2 Average hourly crossings by month

**Evidence:** Line chart titled *Average Hourly Bicycle Crossings by
Month*.

The plotted pattern is seasonal:

-   Counts rise from the winter months toward spring.
-   The highest average appears around **July** (approximately 169
    crossings per hour).
-   Average counts remain relatively high in June and August.
-   Counts decline through autumn and are lowest around December
    (approximately 59).

**Insight:** Bicycle activity appears stronger during the warmer middle
months of the year and weaker during the winter months.

**Qualification:** The chart groups observations by calendar month
across all included years. It shows an average hourly pattern by month,
not total crossings per month. December is represented by December
observations from the included earlier years; the selected period ends
on 30 November 2026.

### 4.3 Weekday versus weekend traffic

**Evidence:** Bar chart titled *Weekday vs Weekend Bicycle Traffic*.

The plotted mean is approximately:

  Day type     Approximate average hourly crossings
  ---------- --------------------------------------
  Weekday                                       131
  Weekend                                        85

**Insight:** The chart indicates substantially higher average hourly
traffic on weekdays than on weekends. This may be consistent with
commuting and other regular weekday travel, although the chart alone
cannot establish the reason.

### 4.4 Average crossings by hour of day

**Evidence:** Line chart titled *Average Bicycle Crossings by Hour*.

The chart shows two clear peaks:

-   A morning peak at approximately **08:00** (around 282 crossings per
    hour).
-   A larger evening peak at approximately **17:00** (around 342
    crossings per hour).

Traffic is low overnight, rises sharply during the morning, remains at a
moderate level through the middle of the day, and rises again during the
late afternoon before declining in the evening.

**Insight:** The two-peak daily profile is consistent with
commuter-style travel patterns. The evening peak is higher than the
morning peak in the displayed average-hourly chart.

## 5. Key findings

1.  The dataset contains **4,048,791 recorded crossings** across the
    34,305 complete hourly observations in the selected period.
2.  The mean hourly count (118.02) is greater than the median (74),
    indicating that high-count hours influence the average.
3.  The monthly chart suggests a seasonal pattern, with the highest
    average hourly activity around July and lower activity in winter.
4.  Weekday average hourly traffic is visibly higher than weekend
    traffic in the chart.
5.  The hourly profile has morning and evening peaks, with the strongest
    plotted peak around 17:00.
6.  Fifteen hourly observations in the selected period have missing
    counts. They were not imputed as zero, because the actual counts are
    unknown.

## 6. Limitations and checks before final submission

-   The year, month, weekday/weekend and hour values in this report are
    approximate readings from screenshots. Recalculate exact values from
    the notebook before presenting them as precise figures.
-   The 2026 yearly bar covers January--November only. Use a comparable
    January--November period for other years if making a direct
    year-over-year comparison.
-   Missing hourly records can make daily totals appear lower. Flag
    incomplete days before using daily totals for forecasting.
-   The high maximum hourly value (951) should be investigated, not
    automatically deleted.
-   The weekday/weekend and hourly charts show association and patterns;
    they do not prove why those patterns occur.
-   The total-versus-sidewalk consistency check should be recorded once
    its output is available.

## 7. Suggested conclusion

The exploratory analysis indicates that Fremont Bridge bicycle traffic
varies substantially by season and time of day. Average hourly activity
is highest around the summer months, weekdays are busier than weekends,
and the hourly profile shows morning and evening peaks, with the largest
peak around 17:00. The overall mean of 118.02 crossings per hour is
higher than the median of 74, suggesting that a smaller number of
high-traffic hours raise the average. Data cleaning identified 15
incomplete hourly observations in the selected period; these were kept
as missing rather than incorrectly treated as zero. These findings
provide a descriptive baseline for the next task, which forecasts daily
crossings and compares the forecast with a seasonal-naive baseline.

------------------------------------------------------------------------

## Evidence source / reproducibility

This report is based on: - The user's notebook output for the overall
statistics and cleaning checks. - The user's screenshots of the yearly,
monthly, weekday/weekend and hourly EDA charts.

For exact chart values, run these expressions in the notebook and
replace the approximate chart readings above with the printed results:

``` python
print(df_eda.groupby('Year')['Total'].mean().round(2))
print(df_eda.groupby('Month')['Total'].mean().round(2))
print(df_eda.groupby('Day Type')['Total'].mean().round(2))
print(df_eda.groupby('Hour')['Total'].mean().round(2))
```
