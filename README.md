# Google Trends as a market research tool

> [!TIP]
> **What can you find out with this framework?** See the [33 questions the workbooks help you answer](QUESTIONS.md): trend, seasonality, regions, related topics and keywords, for one term or several.

A practical framework for market research with Google Trends **for a period of your choice**, for academic and professional use (researchers, analysts and marketing professionals). It is organised in two paths:

- **Analyse a term:** study one brand, product or subject in depth (interest over time, by region, related topics and related queries).
- **Compare terms:** compare up to 5 terms with each other (who leads, who grows, when and where). They can be any terms, related in meaning or not: brands, products, competitors, themes or concepts.

## Which path?

| I want to... | Path | Start with | Workbooks |
|---|---|---|---|
| Understand the market around one brand, product or subject | **Analyse a term** | [STUDY_GUIDE.md](STUDY_GUIDE.md) | [workbooks/Example/Term](workbooks/Example/Term) |
| Compare my brand or product with competitors | **Compare terms** | [guides/Guide_Comparison.md](guides/Guide_Comparison.md) | [workbooks/Example/Comparison](workbooks/Example/Comparison) |

Both paths use the same Nike example (Portugal, past 5 years, November 2021 to November 2026, extractions on 27/11/2026), so the results can be read together.

## Path 1. Analyse a term

Six analysis workbooks (one per Google Trends CSV) and a synthesis workbook that brings their conclusions together. In the example, all the workbooks are imported, classified and answered, and the synthesis contains the overall reflection (worked example).

| Workbook | Type | Content of the example | Step-by-step guide | Reference |
|---|---|---|---|---|
| [Time_Company.xlsm](workbooks/Example/Term/Time_Company.xlsm) | Time | Interest in Nike over time | [Time](guides/Guide_Time.md) | [Time](reference/Reference_Time.md) |
| [Region_Company.xlsm](workbooks/Example/Term/Region_Company.xlsm) | Region | Interest in Nike by region | [Region](guides/Guide_Region.md) | [Region](reference/Reference_Region.md) |
| [Topics_Top.xlsm](workbooks/Example/Term/Topics_Top.xlsm) | Topics | Related topics, Top list | [Topics](guides/Guide_Topics.md) | [Topics](reference/Reference_Topics.md) |
| [Topics_Rising.xlsm](workbooks/Example/Term/Topics_Rising.xlsm) | Topics | Related topics, Rising list | [Topics](guides/Guide_Topics.md) | [Topics](reference/Reference_Topics.md) |
| [Queries_Top.xlsm](workbooks/Example/Term/Queries_Top.xlsm) | Queries | Related queries, Top list | [Queries](guides/Guide_Queries.md) | [Queries](reference/Reference_Queries.md) |
| [Queries_Rising.xlsm](workbooks/Example/Term/Queries_Rising.xlsm) | Queries | Related queries, Rising list | [Queries](guides/Guide_Queries.md) | [Queries](reference/Reference_Queries.md) |
| [Market_Study_Synthesis_Google_Trends.xlsm](workbooks/Example/Term/Market_Study_Synthesis_Google_Trends.xlsm) | Synthesis | Collection of the 6 workbooks and overall reflection (market profile, cross-checks, ideas, limitations) | [Synthesis](guides/Guide_Synthesis.md) | [Synthesis](reference/Reference_Synthesis.md) |

The [study guide](STUDY_GUIDE.md) guides the whole study (period, extraction, workbooks, report and quality criteria) and [QUESTIONS.md](QUESTIONS.md) lists the questions in each Conclusions sheet.

## Path 2. Compare terms

The time and region workbooks with several terms in the same Google Trends query: the Comparison sheet shows the share of search, the trend and the estimated share by region of each term.

| Workbook | Type | Content of the example | Reference |
|---|---|---|---|
| [Time_Companies.xlsm](workbooks/Example/Comparison/Time_Companies.xlsm) | Time | Nike and Adidas over time | [Time](reference/Reference_Time.md) |
| [Region_Companies.xlsm](workbooks/Example/Comparison/Region_Companies.xlsm) | Region | Nike and Adidas by region | [Region](reference/Reference_Region.md) |
| [Time_Products.xlsm](workbooks/Example/Comparison/Time_Products.xlsm) | Time | Nike Air Force and Nike Dunk over time | [Time](reference/Reference_Time.md) |
| [Region_Products.xlsm](workbooks/Example/Comparison/Region_Products.xlsm) | Region | Nike Air Force and Nike Dunk by region | [Region](reference/Reference_Region.md) |

Step-by-step guide: [Guide_Comparison.md](guides/Guide_Comparison.md). The time and region guides ([Time](guides/Guide_Time.md), [Region](guides/Guide_Region.md)) also apply, for the term under analysis.

## Using the workbooks

Each analysis workbook imports the CSV with a button in the Start sheet, calculates the analysis sheets and has a Conclusions sheet where the questions are answered. With one button, the synthesis workbook collects the conclusions of the 6 term workbooks in the same folder, without changing them.

**To carry out another study:** copy the [workbooks/Blank](workbooks/Blank) folder. It holds the same 7 workbooks with no data and no answers, already named as the synthesis expects: import each CSV into its workbook, answer the Conclusions and collect them in the synthesis. The example workbooks in [workbooks/Example](workbooks/Example) can also be reused (the import replaces the data and, in the topics and queries workbooks, deletes the classification), but the example's answers remain and have to be written over. The references also describe the state of a workbook before the first import, which is the state of the Blank workbooks.

**Limits of the example:** the synthesis's period comparison uses the last 12 months of the 5-year series, without the 12-month PDF; the comparisons only include Nike and Adidas, and two Nike models. The example's search queries are kept as typed in Portugal (in Portuguese), because they are data.

## Contents

| Folder or file | Content |
|---|---|
| [STUDY_GUIDE.md](STUDY_GUIDE.md) | Guide to the study of a term for the chosen period |
| [workbooks/Example/Term](workbooks/Example/Term) | Nike example: the 6 analysis workbooks and the synthesis workbook for one term (with macros) |
| [workbooks/Example/Comparison](workbooks/Example/Comparison) | Nike example: the 4 comparison workbooks: brands and products, over time and by region (with macros) |
| [workbooks/Blank](workbooks/Blank) | The 7 workbooks of Path 1 with no data, to start a new study; Timeline and Region also serve for a comparison (with macros) |
| [guides](guides) | Step-by-step guides: one per workbook type, the synthesis and the comparison |
| [reference](reference) | One reference per workbook type: all the sheets, columns, indicators and lists |
| [QUESTIONS.md](QUESTIONS.md) | The 33 questions the workbooks help you answer, by type of analysis |
| [LICENSE](LICENSE) | MIT licence |

## Requirements

- Microsoft Excel 2016 or later, with macros enabled (the workbooks are .xlsm).
- Files downloaded from the internet: right-click > Properties > Unblock, before opening; then Enable Content.
- Do not open the CSV in Excel before importing it.
- Access to [trends.google.com](https://trends.google.com).

## Principles of the analysis

1. The Google Trends index (0 to 100) measures **relative attention** in the chosen period and region, not sales or the number of searches.
2. Use **the same period and the same filters** in all the extractions of the analysis; the scale is recalculated for each extraction.
3. Compare terms only **within the same query**: separate extractions are on different scales.
4. Use the topic classified as "Company" to avoid ambiguity in the name.
5. Attributing an effect to an event requires comparing with other years or with competitors.
6. Every conclusion and every marketing idea states its evidence: workbook, sheet and value.

## Licence

[MIT](LICENSE): it may be used, copied, modified and distributed, for any purpose, provided that the copyright notice and the licence are kept.
