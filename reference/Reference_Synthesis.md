# Sheet and column reference: market study synthesis

*Reference for the [Market_Study_Synthesis_Google_Trends.xlsm](../workbooks/Example/Term/Market_Study_Synthesis_Google_Trends.xlsm) workbook.*

This reference describes all the sheets in the synthesis workbook. For the step-by-step route use the [step-by-step guide](../guides/Guide_Synthesis.md).

**Colours:** yellow = write; green = collected by the macro or calculated.

## Workbook codes

| Code | Workbook | Default file (in the workbooks folder) |
|---|---|---|
| L01 | Company over time | Time_Company.xlsm |
| L02 | Company by region | Region_Company.xlsm |
| L03 | Top topics | Topics_Top.xlsm |
| L04 | Rising topics | Topics_Rising.xlsm |
| L05 | Top queries | Queries_Top.xlsm |
| L06 | Rising queries | Queries_Rising.xlsm |

## Start

| Area | Content |
|---|---|
| C4:C7 | Company, country, period under analysis, comparison period |
| C8 | Date and time of the last collection |
| C9 | Workbooks folder (optional; blank = this workbook's folder) |
| Button | **Collect data from the workbooks** (RecolherDados macro) |
| Rows 12 to 17 | One workbook per row: code, name, type, file (editable), status, date read, marketing question, filters, date of the extraction (rows 2 to 4 of the Conclusions sheet) and path used |

Statuses: "Read"; "Not found" (correct column E); "Error opening"; "Not an analysis workbook" (no Conclusions and Analysis sheets).

How the macro reads: it opens each workbook read-only and without running macros; it reads the Conclusions sheet (rows 2 to 4, the questions numbered from row 5 and the "Summary" table) and the Analysis sheet ("Indicators" and "Highlights" blocks); it closes without saving. If the file given does not exist, it looks for the same name with a suffix (e.g. Time_Company_5years.xlsm). Workbooks folder: C9; if blank, this workbook's folder; on OneDrive or SharePoint, the folder synced to the computer; as a last resort, the macro asks for the folder and saves it in C9.

## Dashboard, Answers and Summaries (collected)

| Sheet | Content for each workbook |
|---|---|
| Dashboard | Title with the term under analysis; Indicator and Value table; Highlight, Item and Value table |
| Answers | No., question and the answer; empty answers in red |
| Summaries | The title and header of the workbook's summary table and the rows filled in |

These sheets are cleared and rewritten at each collection: do not write in them.

## Market profile

Seven blocks, one per dimension. In each row: source (code and question), the workbook's question and the collected answer. Yellow columns, merged across the block: synthesis and confidence (High, Medium, Low).

| Dimension | Sources |
|---|---|
| 1. Products, models and services | L05 Q2, Q7, Q6; L06 Q2; L03 Q3; L04 Q3 |
| 2. Competitors and substitutes | L03 Q9; L04 Q9; L03 Q4; L05 Q5; L06 Q5 |
| 3. Needs and intentions | L05 Q1; L06 Q1; L05 Q2, Q3 |
| 4. Channels, shops and partners | L03 Q10; L04 Q10; L05 Q2 |
| 5. Where the customers are | L02 Q1, Q2, Q4, Q5 |
| 6. When they search | L01 Q1, Q2, Q3, Q4, Q5, Q6, Q8 |
| 7. What is changing | L04 Q5, Q7; L06 Q4; L03 Q8; L01 Q1 |

## Cross-checks

Seven questions that cross-check workbooks (A to G), with the sources for each one and three yellow columns: convergences, contradictions or doubts, conclusion.

## Period comparison

The 5 questions in the study guide (section 6). For questions 1 to 4, the sources for the period under analysis; yellow columns: what the comparison period PDF shows and what changed. Question 5 links to the ideas.

## Ideas

| Column | Content |
|---|---|
| B to D | Idea, evidence (workbook, sheet and values), workbooks that support it (codes) |
| E | No. of sources: counts the codes written in D |
| F to H | Audience and region, success indicator, risk |
| I | Check: evidence missing, add another source (fewer than 2), complete, ok |
| Rows 13 to 18 | Summary rows of each workbook (collected), to reuse in the ideas |

## Limitations

Rows 5 to 10: the main limitation of each workbook (collected: Q9 in time, Q5 in region, Q11 in topics, Q8 in queries). Rows 18 to 21: overall limitations and how they were mitigated.

## Checks

For each workbook: status, no. of questions, answered, summary rows and alert (ok when read, all questions answered and 3 or more summary rows). Overall checks: workbooks read, dimensions with a synthesis, ideas with 2 or more sources, overall limitations and period comparison questions answered.

## Base

Technical sheet filled in by the macro: one row per collected value, with the key code|type|no. (P question, Q answer, S summary row, I indicator, D highlight, R record, T term under analysis). The reflection sheets read this sheet. Do not edit.
