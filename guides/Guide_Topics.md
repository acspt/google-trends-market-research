# Google Trends: analysis of related topics

*Step-by-step guide to completing the [Topics_Top.xlsm](../workbooks/Example/Term/Topics_Top.xlsm) workbook.*

## Aims

Use the related topics Excel workbook to find out which brands, products, people, places and events are associated with a term, what their weight and trend are, and turn that reading into well-founded marketing decisions.

**Route:** question and brand > export the CSV > import (Start) > classify (Data) > read the summary (Analysis) > read each analysis sheet > conclude (Conclusions) > validate.

> **Where to answer**
>
> This guide only explains what to do at each step. **All the answers, including the summary table, are written in Excel, in the Conclusions sheet** (yellow cells in column B and the summary table below). The Excel workbook is what you submit.

> **Before you start: topic or query?**
>
> A query is the exact text people type, in one language. A topic is an entity that Google recognises (brand, product, person, place, concept) and it brings together all the searches about it, in any language and with spelling mistakes.
>
> Topics show the ecosystem of the subject (competitors, substitutes, channels, context). Queries are used to choose keywords: for those, use the [Queries_Top.xlsm](../workbooks/Example/Term/Queries_Top.xlsm) workbook.
>
> **Important:** interest (0 to 100) is relative, it is not the number of searches. A trend is a lead, not proof of demand or of purchase.

**Before you start:** follow the "Before you start" box in the [study guide](../STUDY_GUIDE.md) (unblock the workbook, click Enable Content and do not open the CSV in Excel before importing it).

## Step 1. Define the question and record the extraction

Before opening Google Trends, write the marketing question and decide which is the reference brand. The "Relationship with the brand" (Step 4) depends on this choice.

In Google Trends choose: term or topic, region, period (the period under analysis defined in the [study guide](../STUDY_GUIDE.md); compare with a shorter, more recent period), category, search type and list (Top or Rising).

**Answer in:** Conclusions, row 2 (question, e.g. which competitors and associations appear in searches about brand X in Portugal?). Rows 3 (filters) and 4 (date and time) are filled in by the import; complete row 3 with the term or topic, the reference brand, the category and the search type.

## Step 2. Export the related topics CSV

- On trends.google.com, search for the term or topic with the settings from Step 1.
- Scroll down to the "Related topics" panel (not to be confused with "Related queries").
- Choose the Top list (most searched topics) or the Rising list (topics that grew most).
- Click the download icon (down arrow). The file is called **searched_with_top-searches_topics_...csv** (Top) or **searched_with_rising-searches_topics_...csv** (Rising).

To analyse both lists, use two Excel files, one per list. The workbook imports every topic in the CSV (up to 50, in Google Trends order). In the market study in the [study guide](../STUDY_GUIDE.md), this workbook is used for the period under analysis: the comparison period is analysed on a Google Trends page printed as a PDF, with 5 questions (section 6 of the [study guide](../STUDY_GUIDE.md)).

## Step 3. Start sheet: import the CSV

An empty workbook has no data: the Start sheet shows "(no data yet: use the button above)", the Data sheet is empty and the tables, indicators and charts of the analysis sheets are only filled in after importing the CSV and classifying the topics.

- Click the **Choose related topics CSV...** button and choose the file from Step 2.
- Check the loaded data in the "Data currently loaded" box (file, list, number of topics, region, period, time of the import).

If the workbook rejects the file, the message gives the reason: a queries CSV (use the queries workbook), an interest over time CSV or an interest by region CSV. The import replaces the previous topics and deletes the classification: save a copy before importing another CSV.

## Step 4. Data sheet: classify the topics

Each row is a topic. The colour of the header shows what to do in each column:

| Column | Colour / source | What to do |
|---|---|---|
| No., Topic, Interest (0-100), Change (%) | Blue: Google Trends | Do not change. The type Google gives the topic appears in brackets in the name, e.g. Alien (Law). |
| Topic classification | Yellow: fill in | Choose from the drop-down list what type of entity it is (see the table below). |
| Relationship with the brand | Yellow: fill in | Choose from the list the topic's role relative to the reference brand (see the table below). |
| Notes | Yellow: fill in | Justifications and doubts. The "Breakout" is written here by the import: do not delete it. |
| Reliability | Green: formula | High (interest 5 or more), Medium (2 to 4) or Low (0 to 1). It says whether the interest and the change can be trusted. |
| Interest in the previous period (estimated) | Green: formula | Interest / (1 + change). Approximation of the interest in the previous period. |
| Interest gained (points) | Green: formula | Current interest minus the previous one: each topic's contribution to growth. |
| Quadrant | Green: formula | Position in the interest x growth matrix (Step 6, Matrix sheet). |
| Breakout | Green: formula | Breakout when Google Trends indicates one (growth above 5000%). |

The "Auxiliary (...)" columns are hidden: they sort the rankings. Do not delete them.

### How to choose the topic classification

Read the name and the type in brackets (e.g. Company, Beverage, Website) and choose the closest option. If in doubt, search for the topic on Google. The 18 options, with examples, are in the AUX sheet (columns A and B):

Company; Brand; Product; Product category; Product model; Service; Shop / retailer; Person; Organisation / institution; Event; Place; Sport / activity; Software / app; Website / media; Ingredient / material; Problem / need; Concept / theme; Other.

These labels are a starting point: they should be changed in the AUX sheet (add, rename or remove) to suit the context of the analysis (e.g. categories specific to the company's sector), before classifying.

### How to choose the relationship with the brand

| Relationship | When to use it | Example (hangover tea brand) |
|---|---|---|
| Own brand | The reference brand, its products, ingredients or people linked to it | the brand itself; olive leaf |
| Direct competitor | A brand that sells the same type of product to the same audience | another hangover tea brand |
| Indirect competitor or substitute | A different solution for the same need | paracetamol; isotonic drinks |
| Complementary product | Used together with it: opportunity for partnership or cross-selling | vitamin B; ginger |
| Channel or retailer | Where the product is sold or promoted | pharmacies; supermarkets |
| Market context | Event, place, concept or need that frames the demand | hangover; summer festivals |
| Unrelated | A homonym or a topic with no useful link to the business | football; olive oil (homonym) |

These relationships should also be adapted to the context in the AUX sheet (column D): you can change the names and add relationships (up to 10). Those in rows 3 and 4 (Direct competitor and Indirect competitor or substitute) must keep their position and meaning, because they feed the Competitors sheet. The topic classification accepts up to 20 options. If you rename an option that is already in use, correct the Data sheet.

Classify all the topics before moving on to the summary: the classification, relationship and competitors tables only count the classified topics. Homonyms with no link to the term should be marked as "Unrelated" (or deleted from the Data sheet).

## Step 5. Analysis sheet: read the summary

The Analysis sheet updates itself. It has three blocks: the indicators, the highlights (the first place in each analysis, with a link to the corresponding sheet) and the index of the analysis sheets (click to open; in each sheet, "Back to the summary" returns here).

| Indicator | What it means |
|---|---|
| No. of topics analysed / classified | How many topics there are and how many are already classified |
| Total interest | Sum of the interest of all the topics (basis for the percentages) |
| Concentration in the top 3 | Share of the interest of the 3 most searched topics. High = subject dominated by a few entities |
| Average change | Simple average of the changes. Distorted by extreme values |
| Median change | The middle value of the changes. More representative when there are extreme values |
| Interest-weighted change | Topics with more interest weigh more. Trend of the whole set |
| Breakouts | Number of topics with a Breakout |
| Growing / declining topics | Number with a positive (or Breakout) / negative change |
| Competitors and substitutes | Number of topics classified as direct competitor or substitute |
| Emerging signals | Topics with little interest but growing |
| Low reliability / % of interest with high reliability | How much of the analysis rests on solid data |
| Classification with the largest gain | Type of entity that contributes most to growth |
| Estimated interest gained | Sum of the gains (points). Does not include the topics with a Breakout |

## Step 6. Read each analysis sheet

Each sheet has a title, a "how to read" line, the table and the charts on the right. Read them in the order of the index; the questions for each sheet are answered in the Conclusions sheet.

### Matrix (interest x growth)

**What it shows:** The table of the four quadrants and two charts: the scatter of all the topics (interest on the horizontal axis, on a logarithmic scale; change on the vertical axis) and the % of interest by quadrant.

**How to read it:** Established and growing: core of the term that is still gaining strength. Emerging: little interest but growing (weak signal, validate). Established, stable or declining: established association, defend or monitor. Marginal: secondary or losing relevance. In the chart, the axes cross at the interest threshold (5) and at a change of 0; topics with an interest of 0 appear at 0.5 and Breakouts at the upper limit.

**Question:** Which topics form the established core and which are emerging? **Answer in:** Conclusions, question 1, row 5.

### Reliability

**What it shows:** How many topics and what share of the interest are at each reliability level (high, medium, low), with two charts.

**How to read it:** If many topics have low reliability, the conclusions about them are only leads. Google Trends rounds interest to whole numbers: a topic with 1 may be worth between 0.5 and 1.5, and a change of +1000% on such a small base is unstable.

**Question:** What part of the analysis rests on solid data? Which topics need confirmation? **Answer in:** Conclusions, question 2, row 6.

### Classification

**What it shows:** For each type of entity: number of topics, interest, % of interest, average, weighted and median change, estimated gain and number growing. Three charts: % of interest, gain and weighted change.

**How to read it:** Compare the weight (% of interest) with the dynamics (gain and weighted change): a classification may have little weight but grow strongly.

**Question:** Which types of entity dominate the subject? Which are gaining weight? **Answer in:** Conclusions, question 3, row 7.

### Relationship (competitive map)

**What it shows:** The same table by relationship with the brand, with three charts.

**How to read it:** Compare the % of interest of the own brand with that of the direct competitors and substitutes. Complements and channels suggest partnerships and distribution; the market context shows needs, events and trends.

**Question:** What is the brand's weight relative to competitors and substitutes? Who is growing? **Answer in:** Conclusions, question 4, row 8.

### Growth

**What it shows:** The 10 topics with the largest change (Breakouts first), with the reliability, the classification and the relationship with the brand, and a chart.

**How to read it:** Always read the change together with the reliability: large growth with low reliability is a lead, not a conclusion. In the chart, changes above the limit (500%) are capped at the limit.

**Question:** What opportunities appear? Which are reliable enough to act on? **Answer in:** Conclusions, question 5, row 9.

### Contribution

**What it shows:** The 10 topics with the largest estimated interest gained, in points, with the current and estimated previous interest, and a chart.

**How to read it:** It shows who explains the growth in points, not in %: a large topic at +10% may contribute more than a small one at +1000%.

**Question:** Which topics explain most of the subject's growth? **Answer in:** Conclusions, question 6, row 10.

### Emerging

**What it shows:** Topics with a Breakout or with a change equal to or above the threshold (100%), and a chart.

**How to read it:** These are weak signals: candidates to follow and to validate in other sources before any decision.

**Question:** Which emerging signal is worth validating? How (Google Ads, another extraction, social media)? **Answer in:** Conclusions, question 7, row 11.

### Decline

**What it shows:** The 10 topics with the largest decline, the number and total interest of the declining topics, and a chart.

**How to read it:** A decline in a large topic (e.g. a competitor) is more relevant than in a marginal association.

**Question:** Which associations are losing relevance? Are there risks or opportunities in this decline? **Answer in:** Conclusions, question 8, row 12.

### Competitors

**What it shows:** The topics classified as direct competitor or substitute, sorted by interest, and a chart.

**How to read it:** Only the topics classified in Step 4 appear. If the sheet is empty, check the classification.

**Question:** Which are the main competitors and substitutes? Are they gaining or losing interest? **Answer in:** Conclusions, question 9, row 13.

## Step 7. Conclusions sheet: answer and decide

All the answers are written in column B (yellow) of the Conclusions sheet. Rows 3 and 4 are filled in by the import: complete them. The table shows the row for each answer and where to look for the information.

| Question and row in the Conclusions sheet | Where to look |
|---|---|
| 2 to 4: marketing question; filters; date and time | Step 1 of this guide; Start sheet |
| Questions 1 to 9 (rows 5 to 13): Matrix, Reliability, Classification, Relationship, Growth, Contribution, Emerging, Decline and Competitors | The corresponding sheets |
| Question 10 (row 14): complements, channels, people and events | Relationship; Data sheet filtered by relationship |
| Question 11 (row 15): main limitation | Reliability; type of list; period; manual classification |
| 17 to 23: Synthesis (3 to 5 rows): evidence, interpretation, decision or action | Synthesis of the previous answers |

## Step 8. AUX sheet (reference and adjustments)

The AUX sheet holds the drop-down lists with descriptions and examples (classification, relationship with the brand, quadrants) and the parameters. To add an option to a list, enter it after the last one, without blank rows.

| Parameter (AUX sheet, columns J and K) | Default value | Effect |
|---|---|---|
| High interest threshold | 5 | High reliability and boundary of the established quadrants |
| Medium interest threshold | 2 | Boundary between medium and low reliability |
| Minimum change for an emerging signal | 100% | Which topics go into the Emerging sheet |
| Change limit in the matrix chart | 500% | Maximum value drawn in the change charts |

If you change a threshold, record it in the Limitations. Meaning of each sheet and column: [workbook reference](../reference/Reference_Topics.md).

> **Adapt the AUX sheet to the context**
>
> The lists in the AUX sheet should be changed to suit the context of the analysis (company, sector and marketing question): add options, change the name or description and remove those that do not apply. The parameters should also be adjusted to the context. In this workbook: topic classification (A:B), relationship with the brand (D:E) and thresholds (J:K). The quadrants (G:H) should not be changed.
>
> Adapting the lists before classifying makes the analysis more reflective and reduces interpretation errors: categories that do not fit the business lead to forced classifications (e.g. a lot of weight in "Other" shows that a category is missing).
>
> Rules: consecutive options, without blank rows; if you rename an option that is already in use, also correct the Data sheet; record the changes and the reason in the main limitation (Conclusions sheet).

> **Points to watch when interpreting**
>
> Interest is relative to the most searched topic in the list: do not compare values between extractions. Topics with an interest of 0 to 1 have unstable changes: they are leads, not conclusions.
>
> In the Rising list almost all topics grow: compare with the Top list. The classification is an interpretation by the analyst: justify debatable choices in the Notes column.

## Final checklist (in Excel)

- Conclusions sheet: rows 2 to 15 answered (rows 3 and 4 completed) and Synthesis filled in.
- Loaded data checked in the Start sheet (file, list, region, period).
- All topics with a classification and a relationship with the brand; homonyms marked as "Unrelated".
- Indicators read (pay attention to the median and the reliability).
- Workbook saved with the imported and classified data.
- Emerging signals validated or flagged as "to be validated".
