# Sheet and column reference: related queries

*Reference for the [Queries_Top.xlsm](../workbooks/Example/Term/Queries_Top.xlsm) workbook.*

Reference document

This reference describes all the sheets and columns in the workbook: what they contain, where the values come from, what has to be filled in and how the results are calculated. For the step-by-step route and the instructions for use, use the [step-by-step guide](../guides/Guide_Queries.md).

## Colour code

| Colour | Meaning | What to do |
|---|---|---|
| Dark blue header | Google Trends data or classification | See the colour of the cells below |
| Dark green header | Keyword columns (volume, KD, tail, brand, SERP) | See the colour of the cells below |
| Yellow cells | Input by the user | Choose from the drop-down list or type |
| Light green cells | Formula | Do not change |
| Uncoloured cells | Imported data or auxiliary formulas | Do not change |

## Workbook map

| Sheet | What it is for | Action |
|---|---|---|
| Start | CSV import button and loaded data | Import |
| Data | One row per query: Google Trends data, classification and keywords | Fill in |
| Analysis | Summary: indicators, highlights and index of the analysis sheets | Read |
| Intent | Weight of each search intent | Read |
| What they seek | Weight and trend of each search theme | Read |
| Tail | Weight and trend of the short, mid and long tails | Read |
| Growth | Top 10 growing and declining queries | Read |
| Brand | Own brand, competitor brands and non-brand queries | Read |
| Opportunities | Top 10 by volume per million results (Vol/m) and top 10 with high volume and low KD | Read |
| Groups | Results added up by variant group | Read |
| Conclusions | Interpretation questions and summary table | Fill in (all the answers) |
| AUX | Lists for the classification columns, with descriptions | Adapt to the context (lists and parameters) |

## Initial state (workbook without data)

| Sheet | Before importing | Filled in when |
|---|---|---|
| Start | C9: "(no data yet: use the button above)"; C10 to C14 blank | Importing the CSV |
| Data | Rows 5 to 54 empty (the formulas remain); row 56: "no data imported yet" | Importing (Google Trends data) and classifying (yellow columns) |
| Analysis | Row 2: "no CSV has been imported yet"; indicators at 0 or blank; highlights blank | Importing; the classification indicators require classifying |
| Intent, What they seek, Tail, Brand | Categories with 0 queries; charts without bars | Classifying the corresponding columns in the Data sheet |
| Growth | Top 10 empty | Importing (only queries with a change in % are included) |
| Opportunities | Both tables empty | Entering the volume in row 5, the KD and the number of results in the SERP |
| Groups | Table with one empty row | Filling in the Group column (the table adjusts itself) |
| Conclusions | Blank answers | Importing (filters and date) and answering |

## Start sheet

**"Choose related queries CSV..." button:** imports a searched_with_top-searches_queries_...csv (Top list) or searched_with_rising-searches_queries_...csv (Rising) file. It rejects, with a message, topics, interest over time or interest by region CSV files. It imports every query in the CSV, up to 50 (the capacity of the Data sheet).

| Cell | Content | Source |
|---|---|---|
| C9 File | Name of the imported CSV | Import |
| C10 List | Top or Rising (read from the file name) | Import |
| C11 No. of queries | Queries imported (all those in the CSV, maximum 50) | Import |
| C12 Region; C13 Period | Read from the file name | Import |
| C14 Imported on | Date and time of the import | Import |

When opening the workbook, click "Enable Content". If the red blocked-macros bar appears: close, right-click the file > Properties > Unblock > OK, and open it again.

## Data sheet

**Layout:** rows 1 to 3 for notes (not deleted by the import); row 4 with the headers; rows 5 to 54 with the queries; row 56 with the source (file, list, region and period). The import finds the header row by itself and clears the 50 rows below it, except the formulas.

| Col. | Header | Source / input | Meaning and calculation |
|---|---|---|---|
| A | No. | Import | Order of the query in the CSV. |
| B | Query | Import | Exact text searched. |
| C | Interest (0-100) | Import | Relative interest; 100 is the most searched query in the list. It is not the number of searches. |
| D | Change (%) | Import | Growth compared with the previous period of the same length. Blank when Google indicates a Breakout. |
| E | What they seek | Drop-down list (AUX I) | Theme of the search: product, price, purchase, competitors, problems, information. |
| F | Intent | Drop-down list (AUX B) | Informational, Navigational, Commercial or Transactional (the 4 Semrush types; descriptions in AUX, column C). |
| G | Group (variants) | Type | The same name in variants of the same query (singular and plural, misspellings) to add them up in the Groups sheet. |
| H | Auxiliary (sorting) | Formula | Change with a tie-break by row; sorts the Growth sheet. |
| I | No. of words | Formula | Count of the words in the query. 2 to 4 words are recommended. |
| J | Tail type | Drop-down list (AUX R) | Short (1 to 2 words), mid (3 to 4) or long (5 or more), according to SE Ranking. |
| K | Brand / non-brand | Type (AUX L) | Non-brand, Own brand or Competitor brand. |
| L | Monthly volume | Row 5: type; others: formula | Row 5: actual volume from a keyword tool (SEMrush, Mangools/KWFinder, Moz, SpyFu or KeywordTool.io). Others: interest x volume in row 5 / interest in row 5 (estimated). It indicates the size of the market, it does not prove sales. |
| M | KD (0-100) | Type (0 to 100) | Keyword difficulty, from the same tool: 0 = easy, 100 = very hard. |
| N | No. of results in the SERP | Type | Number of Google results for the query (degree of supply). |
| O | Vol/m results | Formula | Monthly volume / (results / 1,000,000): demand per million pages. |
| P | Auxiliary (groups) | Formula | Added-up interest of the group, in the 1st query of each group; sorts the Groups sheet. |
| Q | Auxiliary (opportunity) | Formula | Vol/m with a tie-break; sorts the Opportunities sheet. |
| R | Auxiliary (low KD) | Formula | Volume with a tie-break when the KD is equal to or below the AUX maximum (V2); sorts the 2nd table in the Opportunities sheet. |

### Rules for the estimated volume

- It is only valid within the same extraction (same term, region, period, category and search type).
- It is unreliable when interest is below 5, because of Google Trends rounding.
- It does not apply to the Rising list, in which the values are growth percentages.
- It should always be presented as "estimated".

## Analysis sheet (summary)

It updates itself. Three blocks: 16 indicators, highlights (the first place in each analysis, with a link to the sheet) and the index of the analysis sheets. In each analysis sheet, the "Back to the summary" link returns here.

| Indicator | Calculation | How to read it |
|---|---|---|
| No. of queries | Queries in the Data sheet | Maximum 50. |
| Queries classified | Queries with "What they seek" filled in | Should equal the number of queries. |
| Total interest | Sum of the interest | Basis for the percentages. |
| Concentration in the top 3 | Interest of the top 3 / total | High = subject dominated by a few general queries. |
| Average change | Average of the changes | Distorted by extreme values. |
| Median change | Middle value of the changes | More representative with extreme values. |
| Interest-weighted change | Sum(interest x change) / interest | Large queries weigh more. |
| Queries without a change | Queries with a blank change | Breakouts. |
| Growing / declining queries | Change > 0 / < 0 | Balance of the trend. |
| Total monthly volume | Sum of the Monthly volume column | Actual (row 5) + estimated. |
| % of interest without a brand | "Non-brand" interest / total | Room to attract people who have not yet chosen a brand. |
| Long-tail queries | Queries with a long tail | Specific opportunities. |
| Variant groups | Number of different groups | Search ideas after combining variants. |
| Dominant intent | Intent with the most interest | Guides the type of content. |
| Best opportunity (Vol/m) | 1st place in the Opportunities sheet | Requires volume and SERP to be filled in. |
| High volume and low KD (highlight) | 1st place in the 2nd table of the Opportunities sheet | Requires volume and KD to be filled in. |

## Analysis sheets

All have the title in row 1, the link to the summary in row 2, a "how to read" sentence in row 3, the table from row 5 (sortable with the arrow in the header) and the charts on the right. The tables by category (Intent, What they seek, Tail, Brand and Groups) use these columns, depending on the sheet:

| Table column | Calculation |
|---|---|
| No. of queries | Queries in the Data sheet with that category |
| Total interest | Sum of the interest of those queries |
| % of interest | The category's interest / sum of the interest of the categories in the table |
| Average change | Simple average of the category's changes |
| Monthly volume (sum); Results in the SERP (average); Vol/m (average) | From columns L, N and O of the Data sheet; in the Brand sheet also the KD (average), from column M |

### Intent

**Table:** Intent, No., Total interest and % of interest.

**Charts:** % of interest by intent.

**How to read it:** Informational calls for content; commercial and transactional call for product pages, comparisons and ads; navigational indicates direct searches for the brand.

### What they seek

**Table:** Theme, No., Total interest, % of interest and Average change.

**Charts:** % of interest and average change by theme.

**How to read it:** It shows what interests or concerns the consumer; growing themes are candidates for content.

### Tail

**Table:** Tail type, No., Total interest, % of interest and Average change.

**Charts:** % of interest and average change by tail type.

**How to read it:** The short tail has more volume and competition; the long tail is more specific, less contested and has clearer intent.

### Growth

**Table:** Top 10 by change (rank, query, change, interest); queries without a change (Breakout) are not included. Below, the number and total interest of the declining queries.

**Charts:** Change of the 10 fastest-growing queries.

**How to read it:** Large growth with low interest is a weak signal: confirm it before acting.

### Brand

**Table:** Brand / non-brand, No., Total interest, % of interest, Average change, Monthly volume (sum), Results in the SERP (average), Vol/m (average) and KD (average).

**Charts:** % of interest and monthly volume by brand / non-brand.

**How to read it:** Many non-brand queries indicate customers still to be won; competitor brand queries show who the brand is compared with.

### Opportunities

**Table:** Top 10 by Vol/m (rank, query, monthly volume, no. of results, Vol/m, KD). Below (rows 19 to 29), the top 10 by volume of the queries with a KD equal to or below the AUX maximum (V2, 30 by default): rank, query, volume, KD, intent. Empty until volume, SERP and KD are filled in.

**Charts:** Vol/m of the 10 best opportunities; volume of the queries with high volume and low KD.

**How to read it:** More demand for less supply of pages and keywords that are easy to rank: candidates for SEO and Google Ads.

### Groups

**Table:** Group, No., Total interest, % of interest, Average change, Volume (sum), SERP (average) and Vol/m (average), sorted by interest. The table adjusts itself to the number of groups when the Group column is edited.

**Charts:** Interest of the 10 heaviest groups.

**How to read it:** It shows the real weight of each search idea after combining variants.

## Conclusions sheet

Rows 2 to 12: Question and Answer (yellow), with 11 questions: 2 marketing question; 3 filters and 4 date and time (filled in by the import, to be completed); 5 Intent; 6 What they seek; 7 Tail; 8 Growth; 9 Brand; 10 Opportunities; 11 Groups; 12 main limitation. Rows 14 to 20: Summary table of the chosen keywords (Keyword; Intent; Volume, actual or estimated; Action: SEO, content, Google Ads), with 5 yellow rows. The 8 analysis questions are numbered from 1 to 8 (rows 5 to 12). This is the sheet where all the questions are answered; the step-by-step guide gives the number and row of each question.

## AUX sheet: lists

The lists and parameters in this sheet should be changed to suit the context of the analysis (see the "Adapt the AUX sheet to the context" box in the step-by-step guide). Up to 8 themes in What they seek; Intent (4), Brand / non-brand (3) and Tail type (3) have a fixed number of options: change the names and descriptions, keeping the order.

Parameter: V2 = maximum KD of an easy keyword (30 by default; may be changed). The drop-down lists in the Data sheet come from here. To add a "What they seek" theme, enter it in column I, right after the last one and without blank rows: the lists and the analysis sheets then include it.

### What they seek (columns I:J)

| Option | Description and examples |
|---|---|
| Product and attributes | Features, models, sizes, colours, materials |
| Price and promotions | Price, discounts, sales, coupons, outlet |
| Store and purchase | Where and how to buy: shop, website, delivery, stock |
| Competitors | Comparison or names of rival brands |
| Problems and complaints | Defects, returns, complaints, negative reviews |
| Information and news | News, history, sponsorships, trivia |
| Other | Does not fit the themes above |

### Intent (B:C), Brand / non-brand (L) and Tail type (R:S)

| List | Options |
|---|---|
| Intent | Informational; Navigational; Commercial; Transactional (Semrush; description and examples in column C) |
| Brand / non-brand | Non-brand; Own brand; Competitor brand |
| Tail type | Short tail (head): up to 2 words; Mid tail (mid): 3 to 4; Long tail (long tail): 5 or more. The number of words is only a guide: also consider the volume and the specificity. |

> **Points to watch when interpreting**
>
> Interest is relative to the most searched query in the list: do not compare values between extractions. With an interest of 1 to 3, the differences between queries are not reliable.
>
> The estimated volume is only valid within the same extraction and does not apply to the Rising list. The classification is an interpretation by the analyst.

Reference for the November 2026 version of the workbook.
