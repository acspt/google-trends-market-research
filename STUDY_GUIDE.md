# Market study with Google Trends for a period

*Study guide for analysing a term: it guides the market study of a company (or of a brand, product or subject) for a period of your choice, using the Excel workbooks in the [workbooks/Example/Term](workbooks/Example/Term) folder. It is suitable for academic and professional use.*

| Field | Fill in |
|---|---|
| Author(s) or team | |
| Company ("Company" topic) | |
| Country | |
| **Period under analysis** | ____________________ (e.g. past 5 years; 01/2022 to 12/2025) |
| Comparison period | ____________________ (e.g. past 12 months) |
| Date and time of the extractions | |

---

## 1. Brief

Choose a company present in the country and carry out a market study with Google Trends data **for the period defined above**: products, competitors, substitutes, audiences, regions, times of year and trends. The outcome is a set of data-based marketing ideas and observations, presented in a technical report.

> **What the study includes**
>
> **Main analysis:** the period under analysis, in the chosen country, with the company's topic classified as "Company", analysed in the Excel workbooks.
>
> **Comparison analysis:** the company's Google Trends page for a shorter, more recent period, printed as a PDF and attached to the report, with 5 questions to understand what has changed compared with the period under analysis.
>
> **Four observations:** interest over time, interest by region, related topics (Top and Rising) and related queries (Top and Rising).
>
> **Outcome:** a technical report with the observations and a profile of the company's market, justified with data.

## 2. Choose the period

The period determines the type of data Google Trends returns and therefore what each workbook can calculate. Choose it **before** extracting the data and use **the same period in all the extractions** of the main analysis.

| Period in Google Trends | Series data | Time workbook: what works | Suitable for |
|---|---|---|---|
| Since 2004 or more than 5 years | Monthly | Everything, including Annual, Seasonality and Forecast | Long-term trend, life cycles |
| Past 5 years | Monthly | Everything, including Annual, Seasonality and Forecast | **Recommended main analysis** |
| Custom range of 2 to 5 years | Depends on the length: check the granularity in the Start sheet of the time workbook | Seasonality with 2 or more years; Forecast only with monthly data covering 24 months or more | A period with a justified start and end (e.g. before and after a change) |
| Past 12 months | Weekly | Trend over time, Peaks, Before and after, Comparison. No reliable seasonality or forecast | Comparison period; what happened recently |
| Past 90 days or less | Daily | Trend over time, Peaks, Before and after, Comparison | A specific campaign or event |

Rules:

- **Seasonality:** needs at least 2 years. With 12 months, each month appears only once: do not draw conclusions about seasonality.
- **Forecast:** only with monthly data covering 24 months or more.
- **Annual:** only complete years count for the highlights; the first and last years of the period are usually incomplete.
- **Region, topics and queries:** they work with any period, but they only show what happened in that period. Lists from different periods cannot be compared value by value.
- **0 to 100 scale:** it is recalculated for each extraction. Values from different periods or extractions cannot be compared directly; compare trends, positions and lists.

Justify the chosen period in the report (what you want to see and why that range).

## 3. Choose the company

- A company (for example, an international brand) with products or services sold in the country.
- Prefer companies with enough interest in the country and the period: if the charts are almost empty or full of zeros, choose another company or a longer period.
- Avoid ambiguous names (a common word). That is why the topic classified as "Company" is used rather than the search term.

## 4. Set up the search in Google Trends

- On trends.google.com, type the company's name and, in the list of suggestions, choose the option classified as **Company** (e.g. "Company name, Company"). Do not choose "Search term".
- Country: the chosen one. **Period: the period under analysis.** Category: All categories. Type: Web Search.
- Record the date and time of each extraction: Google Trends values change from day to day and from one extraction to another.
- The reference brand (topics workbook, Data sheet, Relationship with the brand column) is the chosen company.

> **Topic or term?**
>
> The "Company" topic brings together all searches about the company, in any language and with spelling mistakes, and excludes the other meanings of the name. It is the right starting point for getting to know the company.

## 5. Export the files and analyse them in the Excel workbooks

Each Google Trends chart or list has a download icon (CSV). For the period under analysis, **6 company files** are exported, each analysed in its own Excel workbook. The topics and queries workbooks analyse one list at a time: use one Excel file for the Top list and another for the Rising list. The topics and queries workbooks import every row of the list (up to 50).

> **Before you start (applies to all the Excel workbooks)**
>
> **1. Unblock each workbook:** the workbooks contain macros and Windows may block them: the red "SECURITY RISK" bar appears or, on the button, the message "Cannot run the macro". Close the workbook; in File Explorer, right-click > Properties > General tab > tick Unblock > OK. If they come in a ZIP file, unblock the ZIP before extracting it. On a Mac, when opening, choose Enable Macros.
>
> **2. Enable Content:** when opening each workbook, click Enable Content in the yellow bar. Without this the import button does not work.
>
> **3. Do not open the CSV in Excel:** download the CSV and import it with the button in the Start sheet, without opening or saving it in Excel first, as Excel may change the dates, the percentages and the accents.
>
> **4. One workbook per CSV:** a new import replaces the workbook's data and, in the topics and queries workbooks, deletes the classification. Use a copy of the workbook for each file.

| Observation in Google Trends | CSV file | Excel workbook (Nike example) | Step-by-step guide | Reference |
|---|---|---|---|---|
| Interest over time | time_series_...csv | [Time_Company.xlsm](workbooks/Example/Term/Time_Company.xlsm) | [Time](guides/Guide_Time.md) | [Time](reference/Reference_Time.md) |
| Interest by subregion | by_region_...csv | [Region_Company.xlsm](workbooks/Example/Term/Region_Company.xlsm) | [Region](guides/Guide_Region.md) | [Region](reference/Reference_Region.md) |
| Related topics: Top | searched_with_top-searches_topics_...csv | [Topics_Top.xlsm](workbooks/Example/Term/Topics_Top.xlsm) | [Topics](guides/Guide_Topics.md) | [Topics](reference/Reference_Topics.md) |
| Related topics: Rising | searched_with_rising-searches_topics_...csv | [Topics_Rising.xlsm](workbooks/Example/Term/Topics_Rising.xlsm) | [Topics](guides/Guide_Topics.md) | [Topics](reference/Reference_Topics.md) |
| Related queries: Top | searched_with_top-searches_queries_...csv | [Queries_Top.xlsm](workbooks/Example/Term/Queries_Top.xlsm) | [Queries](guides/Guide_Queries.md) | [Queries](reference/Reference_Queries.md) |
| Related queries: Rising | searched_with_rising-searches_queries_...csv | [Queries_Rising.xlsm](workbooks/Example/Term/Queries_Rising.xlsm) | [Queries](guides/Guide_Queries.md) | [Queries](reference/Reference_Queries.md) |

### Study folder

Save **the 6 workbooks in a single folder** ("Period_under_analysis"), each with the name shown, without the period in the name. The CSV files can go in the same folder. The quickest way is to copy the [workbooks/Blank](workbooks/Blank) folder, whose workbooks are empty and already have these names (in the Nike example in [workbooks/Example/Term](workbooks/Example/Term), the first two are called Time_Company.xlsm and Region_Company.xlsm).

| Workbook to copy | Name of the copy | Content |
|---|---|---|
| Time | Timeline.xlsm | Interest in the term over time |
| Region | Region.xlsm | Interest in the term by region |
| Topics | Topics_Top.xlsm | Related topics, Top list |
| Topics | Topics_Rising.xlsm | Related topics, Rising list |
| Queries | Queries_Top.xlsm | Related queries, Top list |
| Queries | Queries_Rising.xlsm | Related queries, Rising list |

In the same folder, save the synthesis workbook (section 7): the empty one in [workbooks/Blank](workbooks/Blank/Market_Study_Synthesis_Google_Trends.xlsm) or, to see a completed one, the example in [workbooks/Example/Term](workbooks/Example/Term/Market_Study_Synthesis_Google_Trends.xlsm). Next to it, a "Comparison_period" folder for the PDF in section 6.

```
Study folder/
├── Period_under_analysis/
│   ├── Timeline.xlsm ... Queries_Rising.xlsm (6 workbooks)
│   ├── the CSV files
│   └── Market_Study_Synthesis_Google_Trends.xlsm
└── Comparison_period/
    └── Google Trends page as a PDF
```

### In each workbook

- Import the CSV, do the classification required in the Data sheet (topics and queries), read the analysis sheets and answer the questions in the Conclusions sheet, following each workbook's step-by-step guide. The questions are numbered from 1: 9 in the time workbook, 5 in the region workbook, 11 in the topics workbook and 8 in the queries workbook, plus the extraction record and the summary (full list in [CONCLUSIONS_QUESTIONS.md](CONCLUSIONS_QUESTIONS.md)).
- In row 3 of the Conclusions sheet (filters), always write the **period** used.
- If a sheet does not apply to the period (e.g. Seasonality or Forecast with less than 2 years), write "not applicable to the period" and explain why.
- As the workbooks only contain the company, the Comparison sheet of the time and region workbooks does not apply: write "not applicable" in that row of the Conclusions sheet. To compare the company with its competitors, follow the [comparison guide](guides/Guide_Comparison.md) and use the workbooks in [workbooks/Example/Comparison](workbooks/Example/Comparison).
- Adapt each workbook's AUX sheet to the context (company, sector, question) and record the changes in the main limitation.

## 6. Comparison analysis: a shorter, more recent period

The Excel workbooks are not used for the comparison period. In Google Trends, keep the company's topic and the same filters, change the period to the **comparison period** (e.g. "Past 12 months") and print the page as a PDF. Save the PDF in the "Comparison_period" folder and answer these 5 questions in the report, comparing with the results for the period under analysis:

| Question | Where to look on the comparison period page | Compare with (workbooks for the period under analysis) |
|---|---|---|
| 1. Is interest rising, stable or falling? Is it above or below the usual level? | "Interest over time" chart | Time: Analysis (trend) and Annual |
| 2. On which dates were there peaks and which events explain them? Do they coincide with the strong months? | Peaks in the chart | Time: Seasonality and Peaks |
| 3. Are the regions with the most interest the same? Which rise or fall? | "Interest by subregion" map | Region: Ranking |
| 4. Which new products, competitors or themes appear? Which signals from the period under analysis are confirmed? | Related topics and queries (Top and Rising) | Topics (Growth, Competitors) and Queries (Growth) |
| 5. What changes in the marketing ideas given what happened in the comparison period? | The whole page | Ideas in section 8 |

> **Note**
>
> A short period has weekly or daily data and is not enough to measure seasonality. Use the comparison period to see what happened recently and the period under analysis for the trend and seasonality.

## 7. Get to know the company's market: overall reflection

Using the answers in the workbooks' Conclusions sheets, build the profile of the market in the period. Each point should state where the evidence comes from (workbook, sheet and value).

To make this easier, use the synthesis workbook [Market_Study_Synthesis_Google_Trends.xlsm](workbooks/Example/Term/Market_Study_Synthesis_Google_Trends.xlsm) ([step-by-step guide](guides/Guide_Synthesis.md), [reference](reference/Reference_Synthesis.md)). With one button, it collects the conclusions, summaries and indicators of the 6 workbooks (without changing them) and organises the reflection in its own sheets: market profile (the 7 dimensions in the table below), cross-checks between workbooks, period comparison (section 6), ideas (section 8), limitations and checks.

| Market dimension | Where to look |
|---|---|
| Most sought-after products, models and services | Queries (What they seek, Groups, Opportunities); Topics (Classification: Product, Product model) |
| Direct competitors and substitutes | Topics (Relationship, Competitors); Queries (Brand) |
| Needs, problems and intentions of searchers | Queries (Intent, What they seek); Topics (Problem / need, Market context) |
| Channels, shops and partners | Topics (Channel or retailer, Complementary product); Queries (Store and purchase) |
| Where the customers are | Region (Ranking with estimated weight of searches, Groups, Major regions) |
| When they search (seasons, events, trend) | Time (Trend over time, Annual, Seasonality, Peaks, Forecast) |
| What is changing (recent signals) | Rising topics and queries; answers to the 5 questions on the comparison period (section 6) |

## 8. Data-based ideas

Present 3 to 5 marketing ideas (product, communication, channel, price or calendar). An idea only counts if it is linked to data. Use this structure for each idea:

| Element | What to write | Example (illustrative) |
|---|---|---|
| Idea | The proposed action, specific | Paid search campaign in August and September |
| Evidence | The data that justify it: workbook, sheet and values | Time > Seasonality: September with an index of 142; Peaks: September in 4 of the 5 years of the period |
| Audience and region | For whom and where | Region > Ranking: Lisbon and Porto with 45% of the estimated searches |
| Success indicator | How to measure whether it worked | Interest in Google Trends and clicks in Google Ads vs the previous year |
| Risk or limitation | What could make the idea wrong | Relative interest, not volume; confirm with sales data |

## 9. Technical report

A report of 3 to 5 pages, in Word or PDF. Every figure must give its source: Google Trends, country, **period** and date of the extraction, and the workbook and sheet (where useful, the column, row or cell).

Minimum structure:

1. Chosen period and justification.
2. Analysis of the results: interest over time, regions, topics and queries, and the 5 questions on the comparison period.
3. The company's market.
4. Data-based ideas.
5. Limitations.

## 10. Outputs

- [ ] Technical report (PDF).
- [ ] Study folder with the "Period_under_analysis" folder (6 workbooks, the CSV files and the completed synthesis workbook) and the "Comparison_period" folder (PDF).

## 11. Quality criteria

Use these criteria to check the quality of the report and of the Excel workbooks:

| Criterion | What a good study shows |
|---|---|
| Set-up and rigour of the data | "Company" topic, justified period, the same filters and period in all extractions, dates recorded, complete and clearly named workbooks |
| Interest over time | Trend, seasonality and peaks described with values; the effect of an event separated from seasonality; sheets that do not apply to the period flagged |
| Interest by region | Distinction between the value (propensity) and the estimated weight of searches; regions linked to population |
| Related topics and queries | Consistent classification; products, competitors and channels identified; emerging signals read in the light of their reliability |
| Period under analysis versus comparison period | Answers to the 5 questions in section 6 with values from both periods; peaks explained by events and compared with the strong months; regions that changed position; new topics and queries seen in the PDF; no conclusions about seasonality drawn from a short period; consequences for the marketing ideas |
| Data-based ideas | Each idea linked to a workbook, sheet and value, with audience, success indicator and risk |
| Report and limitations | Source of every figure and specific limitations |

## 12. Limitations to keep in mind

1. The index (0 to 100) measures **relative attention** in the chosen period and region, not sales or the number of searches.
2. The scale is recalculated for each extraction: only values from the same extraction can be compared directly.
3. Google Trends uses a sample: values vary between extractions.
4. A search is not a purchase: there is curiosity, criticism and news.
5. Correlation is not causation: the effect of an event can only be attributed by comparing with the same period in other years.
