# Sheet and column reference: interest over time

*Reference for the [Time_Company.xlsm](../workbooks/Example/Term/Time_Company.xlsm) workbook.*

Reference document

This reference describes all the sheets and columns in the workbook: what they contain, where the values come from, what has to be filled in and how the results are calculated. For the step-by-step route use the [step-by-step guide](../guides/Guide_Time.md).

## Colour code

| Colour | Meaning | What to do |
|---|---|---|
| Dark blue header | Google Trends data and analysis tables | Do not change |
| Yellow cells | Input (Notes, term under analysis, event, moving average window, Conclusions) | Type or choose from the list |
| Grey header (hidden columns) | Auxiliary columns: F and G of Trend over time (chart), I of Annual (change between complete years), H of Peaks (sorting) and J to AB of Forecast (trend, indices, check and chart) | Do not change or delete |

## Workbook map

| Sheet | What it is for | Action |
|---|---|---|
| Start | CSV import button and loaded data | Import |
| Data | One row per period: date and values of the terms (CSV data only) | Check; write Notes |
| Analysis | Term under analysis (B3), 10 indicators, 8 highlights and list of sheets | Choose the term; read |
| Trend over time | Value of each period, moving average and difference from the moving average | Read |
| Annual | Average, minimum and maximum value per year and annual change | Read |
| Seasonality | Average value and seasonal index for each month | Read |
| Peaks | 10 largest peaks and 10 largest drops relative to the moving average | Read |
| Before and after | Average before and after an event | Enter the date and the number of periods |
| Comparison | All terms side by side: averages, trend and share (share of search) | Read |
| Forecast | Forecast for the next 12 months (two methods), check and chart | Choose whether to exclude the last period; read |
| Conclusions | Interpretation questions and Summary table (calendar) | Fill in (all the answers) |
| AUX | Moving average parameters and month names | Adapt to the context (moving average window) |

## Initial state (workbook without data)

| Sheet | Before importing | Filled in when |
|---|---|---|
| Start | "(no data yet: use the button above)" | Importing |
| Analysis | B3 blank; indicators blank | Importing (the 1st term is selected in B3) |
| Trend over time, Annual, Seasonality, Peaks, Comparison | Empty tables; charts without data | Importing |
| Forecast | Warning "The forecast needs monthly data covering at least 24 months" | Importing monthly data for 2 years or more |
| Before and after | Message "Enter the event date in B5." | Importing and entering the date |
| Conclusions | Blank answers | Importing (filters and date) and answering |

## Start sheet

**"Choose interest over time CSV..." button:** imports a time_series_...csv or multiTimeline.csv with 1 to 5 terms and up to 300 periods (hour, day, week or month). It rejects, with a message, region, queries or topics CSV files.

| Cell | Content |
|---|---|
| C9 File; C10 Terms | Name of the CSV; imported terms, separated by commas |
| C11 No. of periods; C12 Granularity | Periods imported; hour, day, week or month (from the interval between dates) |
| C13 Country or region; C14 Period; C15 Imported on | From the file name; first and last date; date and time of the import |

## Data sheet

**Layout:** row 1 with the headers; rows 2 to 301 with the periods, in chronological order; row 303 with the source. The import clears rows 2 to 301 and writes the names of the terms in headers C to G.

| Col. | Header | Source | Meaning |
|---|---|---|---|
| A | No. | Import | Order of the period. |
| B | Date | Import | Start of the period (day, week or month; with the time in hourly data). |
| C to G | Name of each term | Import | Value 0 to 100 of each term (up to 5); "<1" becomes 0.5; columns without a term stay empty. |
| H | Notes | Type | Observations (e.g. launch, news, campaign in that period). |

The Data sheet has no calculations. The analysis sheets read the column of the term chosen in Analysis!B3 (name ValorTermo).

## Analysis sheet

B3: term under analysis (list with the terms in the CSV). Rows 5 to 8: 10 indicators. Rows 11 to 19: 8 highlights with a link to the sheet. Then the list of the analysis sheets.

| Indicator | Calculation |
|---|---|
| No. of periods; granularity | Dates in the Data sheet; from the Start sheet |
| Average value; median | Average and middle value of the values of the term under analysis |
| Change in the last 12 months | Average of the 12 months up to the last date / average of the previous 12 months - 1 |
| Period with the maximum / minimum value | Date of the highest / lowest value |
| Trend (points per year) | Slope of the regression line (SLOPE) of the values on the dates, x 365.25 |
| Strongest month (seasonal index) | From the Seasonality sheet |
| Last value | Value of the last period (may be incomplete) |

Highlights: period with the highest and lowest interest; complete year with the highest average value and highest annual growth between complete years (incomplete years are left out); strongest and weakest month; highest peak relative to the moving average; term with the highest average value (from the Comparison sheet).

## Analysis sheets

All have the title in row 1, the link to the summary in row 2 and a "how to read" sentence in row 3; the table starts in row 5 and the charts are on the right. They use the term chosen in Analysis!B3, except the Comparison sheet, which shows all the terms.

### Trend over time

**Table:** Date, Value, Moving average (average of the last N periods, N = window in AUX) and Difference vs the moving average (%) = value / moving average - 1, for all periods. Hidden columns F and G: values for the chart.

**Charts:** Lines for the value and the moving average.

**How to read it:** The moving average shows the trend without the monthly noise; periods well above it are peaks. The first N-1 periods have no moving average.

### Annual

**Table:** Year, No. of periods, Average value, Minimum, Maximum, Change vs the previous year (%) and Complete year? (complete only with all the periods of a year: 12 months, 52 weeks, 365 days; name PerAno in AUX).

**Charts:** Average value per year.

**How to read it:** Only compare complete years; the first and last years are usually incomplete: compare them with the same months of the previous year (Data sheet). The last period may also be half-way through (extraction in the middle of the month).

### Seasonality

**Table:** Month, No. of values, Average value (all years) and Seasonal index = the month's average value / average of all periods x 100.

**Charts:** Seasonal index by month.

**How to read it:** Above 100 = a month stronger than average. It needs 2 or more years; a strong trend also weighs on the index (the months of the last partial year have more recent values).

### Peaks

**Table:** 10 largest peaks and 10 largest drops: Rank, Date, Value, Moving average, Difference vs the moving average (%) and Month. Hidden column H: sorting.

**Charts:** 10 largest peaks.

**How to read it:** Peaks in the same month every year are seasonal; isolated peaks point to events (launch, news, campaign).

### Before and after

**Table:** B5: event date; B6: no. of periods (3 by default). Table: period before (the N periods before the event) and after (the event period and the N-1 following), with dates, no. of periods and average value; Difference (points) and Change (%).

**Charts:** Average value before and after.

**How to read it:** The rise may combine the effect of the event and seasonality: compare with the same period of the previous year.

### Comparison

**Table:** For each term: Average value, Average of the last 12 months, Change in the last 12 months (%), Trend (points per year), Share in the period (%) and Share in the last 12 months (%) (the term's average value / sum of the terms' average values: share of search).

**Charts:** All terms over time (lines; the import rebuilds the series according to the number of terms); share in the period.

**How to read it:** The share shows each term's weight in the searches for the terms compared; compare the share in the period with the share in the last 12 months to see who is gaining ground.

### Forecast

**Table:** B5: exclude the last period (Yes by default, because it is usually incomplete); B6: periods used; B7: last period used. Rows 9 to 11: check, which forecasts the last 12 months using only the earlier data and shows the average error (MAPE) of each method and the most accurate one. Rows 14 to 26: Forecast month, Trend x seasonal index (trend line on the dates x the month's index = average of value / trend in that month, normalised to an average of 1), FORECAST.ETS (Excel's exponential smoothing, 12-month seasonality) and 95% lower and upper limits (FORECAST.ETS.CONFINT).

**Charts:** The last 24 actual months and the two forecasts, with the ETS limits.

**How to read it:** Use the method with the smaller error in the check. It only works with monthly data covering 24 months or more. Values above 100 = above the current maximum. The forecast extends the past and does not anticipate new events.

## Conclusions sheet

Rows 2 to 13: Question and Answer (yellow), with 12 questions: 2 marketing question; 3 filters and 4 date and time (filled in by the import, to be completed); 5 trend (Analysis); 6 Trend over time (moving average and months above and below it); 7 Annual (year with the highest average value and change vs the previous one); 8 Seasonality; 9 Peaks; 10 Before and after; 11 Comparison (only with several terms); 12 Forecast; 13 main limitation. Rows 15 to 21: Summary table of the marketing calendar (Period; Evidence; Action), with 5 yellow rows. The 9 analysis questions are numbered from 1 to 9 (rows 5 to 13). This is the sheet where all the questions are answered; the step-by-step guide gives the number and row of each question.

## AUX sheet

The lists and parameters in this sheet should be changed to suit the context of the analysis (see the "Adapt the AUX sheet to the context" box in the step-by-step guide).

| Cell | Content | Can it be changed? |
|---|---|---|
| B2 | Average interval between periods (days) | No (formula) |
| B3 | Periods per year (12 monthly, 52 weekly, 365 daily) | No (formula) |
| B4 | Automatic moving average window: periods per year, limited to one third of the periods | No (formula) |
| B5 | Chosen window (blank = automatic) | Yes (e.g. 3 for a quarterly average) |
| B6 | Window used (name Janela) | No (formula) |
| D2:E13 | Month numbers and names | No |

> **Points to watch when interpreting**
>
> The values are relative to the highest point of the extraction (= 100), not volumes. Different extractions cannot be compared directly.
>
> The last period may be incomplete. Differences of 1 to 3 points are not relevant; isolated peaks should be confirmed (news, campaigns, other sources).
