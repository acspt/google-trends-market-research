# Sheet and column reference: interest by region

*Reference for the [Region_Company.xlsm](../workbooks/Example/Term/Region_Company.xlsm) workbook.*

Reference document

This reference describes all the sheets and columns in the workbook: what they contain, where the values come from, what has to be filled in and how the results are calculated. For the step-by-step route and the instructions for use, use the [step-by-step guide](../guides/Guide_Region.md).

## Colour code

| Colour | Meaning | What to do |
|---|---|---|
| Dark blue header | Google Trends data (region and terms) | Do not change |
| Medium blue header, light green cells | Calculated columns | Do not change |
| Yellow cells | Input (Notes, term under analysis, map and limits in AUX) | Type or choose from the list |
| Grey header (hidden column J of the Ranking) | Auxiliary column that sorts the Ranking | Do not change or delete |

## Workbook map

| Sheet | What it is for | Action |
|---|---|---|
| Start | CSV import button and loaded data | Import |
| Data | One row per region: values of the terms and calculated columns | Check; write Notes |
| Analysis | Term under analysis (B3), indicators, highlights and list of sheets | Choose the term; read |
| Ranking | All the regions sorted by value | Read |
| Groups | Coastal, inland and autonomous regions | Read |
| Major regions | North, Centre, Lisbon and Tagus Valley, Alentejo, Algarve, Azores, Madeira | Read |
| Comparison | All terms side by side: estimated share of searches, by group and by major region | Read |
| Conclusions | Interpretation questions and Summary table of the priority regions | Fill in (all the answers) |
| AUX | Lists of groups and major regions and map of the regions | Adapt to the context and complete |

## Initial state (workbook without data)

| Sheet | Before importing | Filled in when |
|---|---|---|
| Start | C9: "(no data yet: use the button above)"; C10 to C15 blank | Importing the CSV |
| Data | Rows 2 to 251 empty (the formulas remain); term headers blank; row 253: "no data imported yet" | Importing |
| Analysis | B3 blank; row 2: "no CSV has been imported yet"; indicators at 0 or blank | Importing (the 1st term is selected in B3) |
| Ranking, Groups, Major regions, Comparison | Tables empty or at 0; charts without bars | Importing |
| Conclusions | Blank answers | Importing (filters and date) and answering |

## Start sheet

**"Choose interest by region CSV..." button:** imports a by_region_...csv or geoMap.csv with 1 to 5 terms and up to 250 regions (subregion, country or city). It rejects, with a message, time, queries or topics CSV files. Names of the form "Term: (Country)" become "Term"; "<1" counts as 0.5 and empty cells have no value.

| Cell | Content |
|---|---|
| C9 File; C10 Terms | Name of the CSV; imported terms, separated by commas |
| C11 No. of regions; C12 Geographic level | Regions imported; first column of the CSV (Region, Country, City...) |
| C13 Country or region; C14 Period | Read from the file name (e.g. by_region_PT_20211122-..._20261122-...) |
| C15 Imported on | Date and time of the import |

## Data sheet

**Layout:** row 1 with the headers; rows 2 to 251 with the regions; row 253 with the source. The import clears rows 2 to 251 (except the formulas) and writes the names of the terms in headers C to G.

| Col. | Header | Source | Meaning and calculation |
|---|---|---|---|
| A | No. | Import | Order of the region in the CSV. |
| B | Region | Import | Name of the region as Google Trends writes it (e.g. Lisbon, Porto District). |
| C to G | Name of each term | Import | Value 0 to 100 of each term (up to 5); columns without a term stay empty. |
| H | Group | Formula (AUX map) | Coastal, Inland or Autonomous regions; blank if the region is not in the map. |
| I | Major region | Formula (AUX map) | North, Centre, Lisbon and Tagus Valley, Alentejo, Algarve, Azores or Madeira. |
| J | Population (2021 Census) | Formula (AUX map) | Resident population of the district or autonomous region (INE, 2021 Census); blank if the region is not in the map. |
| K | Notes | Type | Observations. |

The Data sheet only holds the CSV data, the group, the major region and the population. The calculations for the term under analysis (Analysis!B3) are made in the analysis sheets, which read that term's column (name ValorTermo).

## Analysis sheet (summary)

B3: term under analysis (list with the terms in the CSV). Rows 5 to 8: 10 indicators of the term under analysis. Rows 11 to 19: 8 highlights with a link to the sheet. Then the list of the analysis sheets.

| Indicator | Calculation |
|---|---|
| No. of regions; terms in the file | Regions in the Data sheet; terms in headers C to G |
| Average value; median | Average and middle value of the values of the term under analysis |
| Range | Maximum value minus minimum value |
| Region with the maximum / minimum value | Region (name in the CSV) with the highest / lowest value |
| % of regions above average | Regions with a value above average / regions with a value |
| Group with the highest average value; difference between groups | From the Groups sheet: group with the highest average; highest average minus lowest average |

Highlights: region with the highest and lowest interest; group and major region with the highest and lowest average value; term with the highest average value (from the Comparison sheet); region with the largest estimated weight of searches.

## Analysis sheets

All have the title in row 1, the link to the summary in row 2, a "how to read" sentence in row 3, the table from row 5 (sortable with the arrow in the header) and the charts on the right. They use the term chosen in Analysis!B3, except the Comparison sheet, which shows all the terms.

### Ranking

**Table:** Rank, Region, Value, Difference vs the average (points), Group, Major region, Population (2021 Census) and Estimated weight of searches (%), for all the regions (up to 250).

**Charts:** Value by region (the top 30).

**How to read it:** Value: value of the term chosen in Analysis!B3, read directly from that term's column in the Data sheet (C to G). Estimated weight of searches = value x population / sum of (value x population) of all the regions; it assumes the same number of searches per inhabitant. Positive difference = above average. Regions without a value in the CSV are not included. The hidden column J (Row, auxiliary) sorts the Ranking.

### Groups

**Table:** Group, No. of regions, Average value, Median, Minimum, Maximum, Difference vs the overall average and list of the regions; below, the number of regions without a group.

**Charts:** Average value by group.

**How to read it:** The difference compares the group with the average of all the regions. Regions without a group mean that the AUX map needs completing.

### Major regions

**Table:** The same columns, by major region.

**Charts:** Average value by major region.

**How to read it:** Approximate grouping by district (it does not match the NUTS II regions exactly); also compare the minimum and maximum of each major region.

### Comparison

**Table:** For each term: Average value (regions), Population-weighted average (sum of value x population / population of the regions with a value), Estimated share of searches (%) (the term's weighted average / sum of the terms' weighted averages) and Region with the maximum value. Below, two matrices with the average value of each term by group and by major region (colours: darker = higher value).

**Charts:** Estimated share of searches by term; average value of each term by major region (clustered bars, one colour per term; the import rebuilds the series according to the number of terms).

**How to read it:** The estimated share approximates each term's part of the total searches for the terms compared (it assumes the same number of searches per inhabitant). In the matrices, compare the rows: where the difference between terms is smaller, competition is more balanced.

## Conclusions sheet

Rows 2 to 9: Question and Answer (yellow), with 8 questions: 2 marketing question; 3 filters and 4 date and time (filled in by the import, to be completed); 5 Ranking (3 regions with the most interest and 3 with the largest estimated weight); 6 Groups and Major regions; 7 Comparison (only with several terms); 8 factors that explain the differences and how to confirm them; 9 main limitation. Rows 11 to 17: Summary table of the priority regions (Region or group; Evidence: value, estimated weight, group; Decision: priority, message, channel), with 5 yellow rows. The 5 analysis questions are numbered from 1 to 5 (rows 5 to 9). This is the sheet where all the questions are answered; the step-by-step guide gives the number and row of each question.

## AUX sheet: limits, lists and map

The lists and parameters in this sheet should be changed to suit the context of the analysis (see the "Adapt the AUX sheet to the context" box in the step-by-step guide). Up to 10 groups and 12 major regions.

| Columns | Content | Can it be changed? |
|---|---|---|
| D:E | Groups: Coastal, Inland, Autonomous regions (with description) | Yes, add after the last one |
| G:H | Major regions: North, Centre, Lisbon and Tagus Valley, Alentejo, Algarve, Azores, Madeira | Yes, add after the last one |
| J:M | Map: region (name in Google Trends), group, major region, population (INE, 2021 Census) | Yes, complete it for other countries |

### Map of the regions of Portugal (already filled in)

| Major region | Districts and autonomous regions (group) |
|---|---|
| North | Viana do Castelo, Braga and Porto (coastal); Vila Real and Bragança (inland) |
| Centre | Aveiro, Coimbra and Leiria (coastal); Viseu, Guarda and Castelo Branco (inland) |
| Lisbon and Tagus Valley | Lisbon and Setúbal (coastal); Santarém (inland) |
| Alentejo | Évora, Beja and Portalegre (inland) |
| Algarve | Faro (coastal) |
| Azores; Madeira | Autonomous regions |

> **Points to watch when interpreting**
>
> The values are propensities relative to the region with the highest weight, not volumes; the estimated weight (value x population) approximates where the searches are, but inland, where the population is older, it is probably even lower. Differences of 1 to 3 points are not relevant.
>
> The name of the region in the AUX map must be the same as in the CSV; if Google Trends changes a name, the region has no group until the map is corrected.

Reference for the November 2026 version of the workbook.
