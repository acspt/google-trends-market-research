# Google Trends: analysis of interest over time

*Step-by-step guide to completing the [Time_Company.xlsm](../workbooks/Example/Term/Time_Company.xlsm) workbook.*

## Aim

Understand how interest in a term (brand, product, problem) evolves: whether it is growing, in which months it is highest, which peaks and drops there were and what effect an event had, in order to plan the marketing calendar.

> **Where to answer**
>
> This guide only explains what to do at each step. **All the answers, including the summary table, are written in Excel, in the Conclusions sheet** (yellow cells in column B and the "Summary" table below). The Excel workbook is what you submit.

> **How to read the values**
>
> **0 to 100:** interest in each period relative to the period with the most interest (= 100). It is not a number of searches.
>
> **Several terms:** in a comparison, all terms use the same scale: 100 is the highest point of any of them.
>
> **Note:** the last period may be incomplete (extraction in the middle of the month or week); differences of 1 to 3 points are not relevant.

**Before you start:** follow the "Before you start" box in the [study guide](../STUDY_GUIDE.md) (unblock the workbook, click Enable Content and do not open the CSV in Excel before importing it).

## Step 1. Question and extraction

Define the marketing question (e.g. is interest in brand X growing? In which months is it highest?) and choose in Google Trends the term or topic, the terms to compare (up to 5, the maximum the workbook analyses; Google Trends allows up to 8), the country and the period. With 5 years the data are monthly (good for trend and seasonality); with 12 months they are weekly; with 90 days they are daily.

**Answer in:** Conclusions, row 2 (question). Rows 3 (filters) and 4 (date and time) are filled in by the import; complete them with the category and the search type.

## Step 2. Export and import the CSV

- On trends.google.com, search for the term or topic (in the market study in the [study guide](../STUDY_GUIDE.md): the company's topic, classified as Company); the first chart is "Interest over time".

- Click the download icon of that chart (**time_series_...csv** or multiTimeline.csv).

- Open the workbook and click the **Choose interest over time CSV...** button in the Start sheet.

- In the Start sheet, check the number of periods, the granularity (month, week, day) and the period.

If the workbook rejects the file, the message says why (region, queries or topics CSV). Up to 300 periods and up to 5 terms are used.

## Step 3. Analysis sheet: summary

With several terms, choose the term under analysis in cell **B3**. Read the indicators and highlights:

| Indicator | What it means |
|---|---|
| Average value; median | Typical interest in the period |
| Change in the last 12 months | Average of the last 12 months vs the previous 12: recent growth |
| Trend (points per year) | Average rise (+) or fall (-) per year, from the regression line |
| Period with the maximum / minimum value | When interest was highest and lowest |
| Strongest month; last value | Month with the highest seasonal index; value of the last period (may be incomplete) |

**Answer in:** Conclusions, question 1, row 5 (is interest growing, stable or falling?).

## Step 4. Analysis sheets

Each sheet has a table, a chart on the right and a link back to the summary.

### Trend over time

Value of each period and moving average (average of the last 12 months with monthly data: each average includes one month of each kind, which removes seasonality and shows the trend; the window can be changed in the AUX sheet). The difference from the moving average shows peaks (+) and drops (-).

**Answer in:** Conclusions, question 2, row 6.

### Annual

Average, minimum and maximum value of each year and change vs the previous year. Watch out for incomplete years (first and last).

**Answer in:** Conclusions, question 3, row 7.

### Seasonality

Average value of each month, combining all years, and seasonal index (100 = average). Needs 2 or more years of data.

**Answer in:** Conclusions, question 4, row 8.

### Peaks

The 10 largest peaks and the 10 largest drops relative to the moving average, with the month. Peaks in the same month every year are seasonal; isolated peaks point to events.

**Answer in:** Conclusions, question 5, row 9.

### Before and after

Enter in B5 the date of an event (campaign, launch, news) and in B6 the number of periods; the workbook compares the average before with the average after. Compare with the same period of the previous year, to separate the event from seasonality.

**Answer in:** Conclusions, question 6, row 10.

### Comparison (only with several terms)

All terms side by side: average value, average and change in the last 12 months, trend and share (share of search), with a line chart of all the terms. See the [comparison guide](Guide_Comparison.md).

**Answer in:** Conclusions, question 7, row 11.

### Forecast

Forecast for the next 12 months with two methods (trend x seasonal index and FORECAST.ETS, with a 95% interval). The check forecasts the last 12 months using only the earlier data and shows the average error of each method: use the one with the smaller error. By default, the last period (often incomplete) is left out (cell B5). It only works with monthly data covering 24 months or more.

**Answer in:** Conclusions, question 8, row 12.

## Step 5. Conclusions and decision

| What to write in the Conclusions sheet | Question and row |
|---|---|
| Main limitation of the analysis | Question 9, row 13 |
| Summary: marketing calendar with 3 to 5 periods, the evidence (seasonality, peaks, trend) and the action (campaign, content, budget) | "Summary" table, rows 17 to 21 |
| **Adapt the AUX sheet to the context**<br>The parameters and the list in the AUX sheet should be changed to suit the context of the analysis: the moving average window (B5), if the business cycle is not annual (e.g. 3 for a quarterly cycle with monthly data), and the month names (column E).<br>A window suited to the business cycle makes the analysis more reflective and reduces interpretation errors (e.g. confusing seasonality with trend).<br>Record the changes and the reason in the main limitation (Conclusions sheet). |  |
| **Points to watch**<br>Interest is relative to the highest point of the extraction: do not compare values between different extractions. A rise may come from a one-off event: check whether it repeats.<br>Anticipating is better than reacting: if interest rises every year in September, the campaign should start earlier (August).<br>The forecast extends the past: it does not anticipate new events. Values above 100 mean above the current maximum. |  |

## Checklist (in Excel)

- Conclusions sheet: rows 2 to 13 answered (rows 3 and 4 completed).
- Date of an event entered in the Before and after sheet.
- "Summary" table with 3 to 5 periods of the marketing calendar.
- Workbook saved with the imported data.

Meaning of each sheet and column: [workbook reference](../reference/Reference_Time.md).
