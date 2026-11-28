# Google Trends: analysis of interest by region

*Step-by-step guide to completing the [Region_Company.xlsm](../workbooks/Example/Term/Region_Company.xlsm) workbook.*

## Aim

Find out in which regions a term (brand, product, problem) has more and less weight in searches and decide where to communicate or sell first.

> **Where to answer**
>
> This guide only explains what to do at each step. **All the answers, including the priority regions table, are written in Excel, in the Conclusions sheet** (yellow cells in column B and the "Summary" table below). The Excel workbook is what you submit.

> **How to read the values**
>
> **0 to 100:** weight of the term in each region's searches, relative to the region where that weight is highest (= 100). It is not a number of searches: a small region can have a high value.
>
> **Several terms:** in a comparison, the values for each region add up to about 100 and show each term's share in that region.
>
> **Note:** differences of 1 to 3 points between regions are not relevant.

**Before you start:** follow the "Before you start" box in the [study guide](../STUDY_GUIDE.md) (unblock the workbook, click Enable Content and do not open the CSV in Excel before importing it).

## Step 1. Question and extraction

Define the marketing question (e.g. in which regions of Portugal does brand X attract most interest?) and choose in Google Trends the term or topic, the terms to compare (up to 5, the maximum the workbook analyses; Google Trends allows up to 8), the country, the map level and the period.

**Answer in:** Conclusions, row 2 (question). Rows 3 (filters) and 4 (date and time) are filled in by the import; complete them with the category and the search type.

## Step 2. Export and import the CSV

- On trends.google.com, search for the term or topic (in the market study in the [study guide](../STUDY_GUIDE.md): the company's topic, classified as Company), and scroll down to the "Interest by subregion" map.
- Click the download icon (**by_region_...csv**).
- Open the workbook and click the **Choose interest by region CSV...** button in the Start sheet.
- In the Data sheet, check that every region has its Group and Major region filled in.

If the workbook rejects the file, the message says why (time, queries or topics CSV). If a region has no group, add it to the map in the AUX sheet with the same name as in the CSV.

The groups (AUX sheet, column D, up to 10) and the major regions (column G, up to 12) should also be adapted to the context of the analysis (e.g. grouping the regions by the company's sales areas or shop network). After changing them, update each region's group and major region in the map (columns K and L) and import the CSV again.

## Step 3. Analysis sheet: summary

With several terms, choose the term under analysis in cell **B3**. Read the indicators and highlights:

| Indicator | What it means |
|---|---|
| Average value; median | Typical interest across the regions |
| Range | Difference between the highest and the lowest region |
| Region with the maximum / minimum value | The extremes of the map |
| % of regions above average | Below 50%: a few regions pull the average up |
| Group with the highest average value; difference between groups | Coastal, inland or autonomous regions |

## Step 4. Analysis sheets

Each sheet has a table, a chart on the right and a link back to the summary.

### Ranking

Regions sorted by value, with the difference from the average (+ above, - below), the population (2021 Census) and the estimated weight of searches (value x population, as a % of the total). Compare the top 3 by Value with the top 3 by Weight.

**Answer in:** Conclusions, question 1, row 5.

### Groups and Major regions

Average, minimum and maximum value of the coastal areas, the inland areas and the autonomous regions, and of each major region.

**Answer in:** Conclusions, question 2, row 6.

### Comparison (only with several terms)

All terms side by side: estimated share of searches (weighted by population) and the average value of each term by group and by major region. See the [comparison guide](Guide_Comparison.md).

**Answer in:** Conclusions, question 3, row 7.

## Step 5. Conclusions and decision

| What to write in the Conclusions sheet | Question and row |
|---|---|
| Factors that may explain the differences and how to confirm them (INE, Pordata, sales) | Question 4, row 8 |
| Main limitation of the analysis | Question 5, row 9 |
| Summary: 3 to 5 priority regions or groups, with the evidence (value, estimated weight, group) and the decision (priority, message, channel) | "Summary" table, rows 13 to 17 |

> **Adapt the AUX sheet to the context**
>
> The lists in the AUX sheet should be changed to suit the context of the analysis (company, sector and marketing question): add options, change the name or description and remove those that do not apply. The parameters should also be adjusted to the context. In this workbook: groups (column D), major regions (G) and the map of the regions (J to M: group, major region and population of each region).
>
> Adapting the lists makes the analysis more reflective and reduces interpretation errors (e.g. grouping the regions by the company's shop network or sales areas).
>
> Rules: consecutive options, without blank rows; the name of the region in the map must be the same as in the CSV; record the changes and the reason in the main limitation (Conclusions sheet).

> **Points to watch**
>
> A high value does not mean many searches: for the budget, use the estimated weight in the Ranking (it assumes the same number of searches per inhabitant in every region).
>
> An ambiguous term (e.g. "Apple") picks up other meanings; prefer the topic. Confirm the differences with other sources (population, sales, INE) before deciding.

## Checklist (in Excel)

- Conclusions sheet: rows 2 to 9 answered (rows 3 and 4 completed).
- "Summary" table with 3 to 5 priority regions or groups.
- Workbook saved with the imported data.

Meaning of each sheet and column: [workbook reference](../reference/Reference_Region.md).
