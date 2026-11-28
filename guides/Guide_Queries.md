# Google Trends: analysis of related queries

*Step-by-step guide to completing the [Queries_Top.xlsm](../workbooks/Example/Term/Queries_Top.xlsm) workbook.*

## Aims

Use the related queries Excel workbook to understand what people type when they search for a subject, with what intent, and which keywords have the most demand and the least competition, in order to decide on content, SEO and Google Ads.

**Route:** question > export the CSV > import (Start) > classify and complete (Data) > read the summary (Analysis) > read each analysis sheet > conclude (Conclusions) > validate. Protocol followed: define the question, set up and record, export, clean, classify, interpret, compare, validate and conclude.

> **Where to answer**
>
> This guide only explains what to do at each step. **All the answers, including the summary table, are written in Excel, in the Conclusions sheet** (yellow cells in column B and the summary table below). The Excel workbook is what you submit.

> **Before you start: query or topic?**
>
> A query is the exact text people type, in one language (e.g. "sapatilhas nike baratas", cheap nike trainers). That is why it is the basis for choosing SEO and Google Ads keywords.
>
> A topic brings together all the searches about an entity, in any language. To map competitors, substitutes and context use the [Topics_Top.xlsm](../workbooks/Example/Term/Topics_Top.xlsm) workbook.
>
> **Important:** interest (0 to 100) is relative, it is not the number of searches. The monthly volume and the KD (keyword difficulty) are obtained from another tool (SEMrush, Mangools/KWFinder, Moz, SpyFu or KeywordTool.io). The volume indicates the size of the market, it does not prove sales.

> **How to read the Google Trends columns**
>
> **Interest (0-100):** relative value; 100 is the most searched related query. It is not the number of searches.
>
> **Change (%):** growth compared with the previous period of the same length. Negative values indicate a loss of interest; blank when Google indicates a Breakout.
>
> **Low volume:** queries with low volume do not appear; with interest values of 1 to 3 the differences between queries are not reliable.

**Before you start:** follow the "Before you start" box in the [study guide](../STUDY_GUIDE.md) (unblock the workbook, click Enable Content and do not open the CSV in Excel before importing it).

## Step 1. Define the question and record the extraction

Define the marketing question (e.g. which keywords should we use to attract customers to brand X in Portugal?) and choose in Google Trends: term or topic, own brand and main competitors, region, period (the period under analysis defined in the [study guide](../STUDY_GUIDE.md); compare with a shorter, more recent period), category, search type and list (Top or Rising).

**Answer in:** Conclusions, row 2 (question). Rows 3 (filters) and 4 (date and time) are filled in by the import; complete row 3 with the term or topic, the brand, the category and the search type.

## Step 2. Export the related queries CSV

- On trends.google.com, search for the term or topic (in the market study in the [study guide](../STUDY_GUIDE.md): the company's topic, classified as Company), with the settings from Step 1.
- Scroll down to the "Related queries" panel (not to be confused with "Related topics").
- Choose the Top list (most searched queries) or the Rising list (queries that grew most).
- Click the download icon. The file is called **searched_with_top-searches_queries_...csv** (Top) or **searched_with_rising-searches_queries_...csv** (Rising).

To analyse both lists, use two Excel files, one per list. The workbook imports every query in the CSV (up to 50, in Google Trends order). The volume estimate (Step 4) does not apply to the Rising list. In the market study in the [study guide](../STUDY_GUIDE.md), this workbook is used for the period under analysis: the comparison period is analysed on a Google Trends page printed as a PDF, with 5 questions (section 6 of the [study guide](../STUDY_GUIDE.md)).

## Step 3. Start sheet: import the CSV

An empty workbook has no data: the Start sheet shows "(no data yet: use the button above)", the Data sheet is empty and the tables, indicators and charts of the analysis sheets are only filled in after importing the CSV and classifying the queries.

- Click the **Choose related queries CSV...** button and choose the file from Step 2.
- Check the loaded data in the box in the Start sheet (file, list, number of queries, region, period, time of the import).

If the workbook rejects the file, the message gives the reason: a topics CSV (use the topics workbook), an interest over time CSV or an interest by region CSV. The import replaces the previous queries and deletes the classification: save a copy before importing another CSV.

## Step 4. Data sheet: classify and complete the queries

Each row is a query (the headers are in row 4 and the data start in row 5). The colour shows what to do in each column:

| Column | Colour / source | What to do |
|---|---|---|
| No., Query, Interest (0-100), Change (%) | Blue: Google Trends | Do not change. |
| What they seek | Yellow: list | The theme of the consumer's search (7 options, see below). |
| Intent | Yellow: list | One of the four Semrush intents in the table below (AUX sheet, columns B:C, with description and examples). |
| Group (variants) | Yellow: type | Type the same name in variants of the same query (e.g. course and courses) to add them up. |
| No. of words | Green: formula | Automatic count; expressions of 2 to 4 words are the recommended ones. |
| Tail type | Yellow: list | Short tail (head, 1 to 2 words), mid tail (mid, 3 to 4) or long tail (long tail, 5 or more), according to SE Ranking. |
| Brand / non-brand | Yellow: type | Non-brand, Own brand or Competitor brand (AUX sheet, column L). |
| Monthly volume | Yellow in row 5; formula in the others | In row 5, the actual volume of the 1st query (SEMrush, Mangools/KWFinder, Moz, SpyFu or KeywordTool.io). The other rows are estimated: interest x volume in row 5 / interest in row 5. |
| KD (0-100) | Yellow: type | Keyword difficulty, from the same tool: 0 = easy to rank, 100 = very hard. |
| No. of results in the SERP | Yellow: type | Number of results Google shows when searching for the query (degree of supply). |
| Vol/m results | Formula | Monthly volume per million results: demand relative to supply. High values = more opportunity. |

Rows 1 to 3 are for notes and are not deleted by the import. The import clears the 50 rows below the header (classification, group, volume, KD and SERP): fill in these columns after importing.

The "Auxiliary (...)" columns sort the tables in the analysis sheets: do not delete them. Classify all the queries: the tables only count the classified queries.

### How to classify

**What they seek** (AUX sheet, columns I:J): Product and attributes; Price and promotions; Store and purchase; Competitors; Problems and complaints; Information and news; Other. These labels are a starting point: they should be changed in the AUX sheet (add, rename or remove) to suit the context of the analysis (e.g. themes specific to the company's sector), before classifying.

| Intent | What the user wants | Example |
|---|---|---|
| Informational | To learn or know something (what, why, how) | what is digital marketing; marketing manager salary |
| Navigational | To reach a specific website, page or brand | nike; google ads login |
| Commercial | To compare products, services or brands before deciding (best, vs, reviews) | best digital marketing course; nike vs adidas |
| Transactional | To act: buy, book or subscribe (buy, for sale, near me) | buy nike air max; marketing agency near me |

The 4 types follow Semrush (4 types of keywords in SEO). Local searches (near me) and job or salary searches are classified by what the person wants to do: know (informational) or act (transactional).

The other lists should also be adapted to the context in the AUX sheet: What they seek (column I) accepts up to 8 themes; Intent (column B, 4 options), Brand / non-brand (L, 3) and Tail type (R, 3, with the word limits in S2:S3) have a fixed number of options: change the names and descriptions, keeping the order, because each position has its own calculation. If you rename an option that is already in use, correct the Data sheet.

### How to complete the volume, KD and SERP

- In a keyword tool (SEMrush, Mangools/KWFinder, Moz, SpyFu or KeywordTool.io), look up the query in **row 5** (the one with the highest interest), for Portugal, and enter the average monthly volume in the Monthly volume column. The workbook estimates the volume of the others. The volume indicates the size of the market, it does not prove sales.
- In the same tool, enter the **KD** (0 to 100) of the relevant queries in the KD column. The Opportunities sheet shows the queries with high volume and low KD (up to 30 by default; the limit is in the AUX sheet, cell V2).
- The estimate is only valid within the same extraction (same term, region, period, category and search type) and is unreliable when interest is below 5. Always present these values as "estimated".
- Search for each relevant query on Google and enter the number of results in the No. of results in the SERP column. The Vol/m results column is calculated automatically.

## Step 5. Analysis sheet: read the summary

The Analysis sheet updates itself and summarises the results in three blocks: indicators, highlights (the first place in each analysis, with a link to the sheet) and the index of the analysis sheets (click to open; in each sheet, "Back to the summary" returns here).

| Indicator | What it means |
|---|---|
| No. of queries / classified | How many queries there are and how many already have "What they seek" filled in |
| Total interest; concentration in the top 3 | Basis for the percentages; share of the interest of the 3 most searched queries |
| Average, median and weighted change | Trend of the whole set. The median resists extreme values; the weighted change gives more weight to the queries with more interest |
| Growing / declining queries | Number with a positive / negative change |
| Total monthly volume | Sum of the actual volume (row 5) and the estimated volume of the other queries |
| % of interest without a brand | Weight of the searches that have not yet chosen a brand |
| Long-tail queries; variant groups | Specific queries; number of search ideas after combining variants |
| Dominant intent; best opportunity | Intent with the most interest; query with the highest Vol/m |

## Step 6. Read each analysis sheet

Each sheet has a title, a link back to the summary, a "how to read" line, the table (sortable with the arrow in the header) and the charts on the right. Read them in the order of the index; the questions for each sheet are answered in the Conclusions sheet.

### Intent sheet

**What it shows:** Number of queries, interest and % of interest by intent, and a chart.

**How to read it:** Many informational queries call for content (articles, guides); commercial and transactional queries call for product pages, comparisons and ads.

**Question:** Which intent dominates? What type of content or action does this suggest? **Answer in:** Conclusions, question 1, row 5.

### What they seek sheet

**What it shows:** Number of queries, interest, % of interest and average change by theme (product, price, purchase, competitors, problems, information). Two charts: % of interest and average change.

**Question:** Which themes concentrate the consumer's interest? **Answer in:** Conclusions, question 2, row 6.

### Tail sheet

**What it shows:** Weight and change of the short-tail, mid-tail and long-tail queries, with two charts.

**How to read it:** The short tail has high volume and strong competition; the long tail has less volume, but it is more specific, less contested and has clearer intent.

**Question:** Are there mid-tail or long-tail queries with enough interest to work on? **Answer in:** Conclusions, question 3, row 7.

### Growth sheet

**What it shows:** Top 10 queries with the largest change (queries without a change, because of a breakout, are not included) and the number and total interest of the declining queries. Chart of the change of the top 10.

**How to read it:** Large growth with low interest is a weak signal: confirm it before acting.

**Question:** Which queries are emerging opportunities? Which queries are losing interest? **Answer in:** Conclusions, question 4, row 8.

### Brand sheet

**What it shows:** Weight of the queries with the own brand, with competitor brands and without a brand, with the volume, the results in the SERP and the Vol/m. Two charts: % of interest and monthly volume.

**How to read it:** Many non-brand queries indicate room to attract customers who have not yet chosen a brand.

**Question:** What is the weight of the own brand relative to competitors and to non-brand queries? **Answer in:** Conclusions, question 5, row 9.

### Opportunities sheet

**What it shows:** Top 10 queries with the highest monthly volume per million results (Vol/m), with the KD; below it, the top 10 queries with high volume and low KD. Two charts.

**How to read it:** These are the queries with the most demand relative to the supply of pages and the easiest to rank: candidates for SEO and Google Ads. They only appear after filling in the volume, KD and SERP.

**Question:** Which three queries would you choose to work on first? Why? **Answer in:** Conclusions, question 6, row 10.

### Groups sheet

**What it shows:** Interest, volume and Vol/m added up by variant group, sorted by interest. Chart of the 10 groups with the most interest.

**How to read it:** It shows the real weight of each search idea after combining singulars, plurals and variants.

**Question:** Which group of queries has the most weight after combining the variants? **Answer in:** Conclusions, question 7, row 11.

## Step 7. Conclusions sheet: answer and decide

All the answers are written in column B (yellow) of the Conclusions sheet. Rows 3 and 4 are filled in by the import: complete them. The table shows the row for each answer and where to look for the information.

| Question and row in the Conclusions sheet | Where to look |
|---|---|
| 2 to 4: marketing question; filters; date and time | Step 1 of this guide; Start sheet |
| Questions 1 to 7 (rows 5 to 11): Intent, What they seek, Tail, Growth, Brand, Opportunities and Groups | The corresponding sheets |
| Question 8 (row 12): main limitation | Low interest; estimated volume; type of list; manual classification |
| 14 to 20: Summary of the chosen keywords (3 to 5): keyword, intent, volume, action | Synthesis of the previous answers |

## Step 8. AUX sheet (reference and adjustments)

The AUX sheet holds the drop-down lists and their descriptions: intent (B), what they seek (I:J), brand / non-brand (L) and tail type (R:S). To add a "What they seek" theme, enter it after the last one in column I, without blank rows: the lists and the Analysis sheet then include it.

The detailed meaning of each sheet, column, indicator and list is in the [workbook reference](../reference/Reference_Queries.md).

> **Adapt the AUX sheet to the context**
>
> The lists in the AUX sheet should be changed to suit the context of the analysis (company, sector and marketing question): add options, change the name or description and remove those that do not apply. The parameters should also be adjusted to the context. In this workbook: intent (B), what they seek (I:J), brand / non-brand (L), tail type (R:S) and maximum KD (V2).
>
> Adapting the lists before classifying makes the analysis more reflective and reduces interpretation errors: categories that do not fit the business lead to forced classifications (e.g. a lot of weight in "Other" shows that a category is missing).
>
> Rules: consecutive options, without blank rows; if you rename an option that is already in use, also correct the Data sheet; record the changes and the reason in the main limitation (Conclusions sheet).

> **Points to watch when interpreting**
>
> Interest is relative to the most searched query in the list: do not compare values between extractions. With an interest of 1 to 3 the differences between queries are not reliable.
>
> The estimated volume is only valid within the same extraction and does not apply to the Rising list. The classification is an interpretation by the analyst: justify debatable choices.

## Final checklist (in Excel)

- Conclusions sheet: rows 2 to 12 answered (rows 3 and 4 completed) and the Summary of keywords filled in.
- All the queries classified (yellow columns) and variants grouped in the Group column.
- Actual volume in row 5, KD and number of results in the SERP for the relevant queries.
- Workbook saved with the imported and classified data.
