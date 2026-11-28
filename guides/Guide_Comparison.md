# Google Trends: comparing several terms

*Step-by-step guide for comparing up to 5 terms (any terms, related in meaning or not: brands, products, competitors, themes or concepts) with the workbooks in [workbooks/Example/Comparison](../workbooks/Example/Comparison).*

## Aim

Find out which of several terms attracts more attention, which is growing, when each one is searched for and where each one is stronger, in order to position a brand or a product against its competitors.

Use this path when the question compares terms (e.g. "Is Nike gaining or losing ground to Adidas?", "Which model is searched for more, the Air Force or the Dunk?"). To study a single term in depth, use the [workbooks/Example/Term](../workbooks/Example/Term) path and the [study guide](../STUDY_GUIDE.md).

> **What a comparison measures**
>
> In a comparison, Google Trends puts all the terms on **the same scale**: 100 is the highest point of any of them. That is what makes the terms comparable, and it only holds **within the same extraction**. Two terms extracted separately cannot be compared.
>
> The shares calculated by the workbooks (share of search) are shares **among the terms compared**, not market shares. Adding or removing a term changes every share.

**Before you start:** follow the "Before you start" box in the [study guide](../STUDY_GUIDE.md) (unblock the workbook, click Enable Content and do not open the CSV in Excel before importing it).

## Which workbooks

Only the time and region workbooks compare terms; the topics and queries workbooks analyse one term at a time.

| Comparison | Google Trends CSV | Workbook (Nike example) | What it compares |
|---|---|---|---|
| Brands over time | Interest over time (time_series_...csv) | [Time_Companies.xlsm](../workbooks/Example/Comparison/Time_Companies.xlsm) | Nike and Adidas: trend, seasonality, share of search |
| Brands by region | Interest by subregion (by_region_...csv) | [Region_Companies.xlsm](../workbooks/Example/Comparison/Region_Companies.xlsm) | Nike and Adidas: estimated share in each region |
| Products over time | Interest over time (time_series_...csv) | [Time_Products.xlsm](../workbooks/Example/Comparison/Time_Products.xlsm) | Nike Air Force and Nike Dunk: trend, seasonality, share |
| Products by region | Interest by subregion (by_region_...csv) | [Region_Products.xlsm](../workbooks/Example/Comparison/Region_Products.xlsm) | Nike Air Force and Nike Dunk: estimated share in each region |

The four example workbooks are completed (Portugal, past 5 years, extractions on 27/11/2026). To make your own comparison, use the empty [Timeline.xlsm](../workbooks/Blank/Timeline.xlsm) or [Region.xlsm](../workbooks/Blank/Region.xlsm) in [workbooks/Blank](../workbooks/Blank), or copy one of the examples and import your CSV: the import replaces the data, but the example's answers in the Conclusions sheet have to be written over.

## Step 1. Question and terms

- Write the marketing question with the terms to compare (e.g. in which regions is our brand stronger than the main competitor?).
- Choose **2 to 5 terms**. They can be any terms, related in meaning or not (e.g. two brands, two products, or a brand and a theme). Shares are easiest to read when the terms are of the same type: brands with brands (all as "Company" topics), products with products. Google Trends allows up to 8, but the workbooks analyse up to 5.
- Prefer topics to search terms; if a term has no topic, say so in the limitations.
- Choose the terms with data: the competitors that appear in the related topics and queries (Topics_Top, Queries_Top) are good candidates.

**Answer in:** Conclusions, row 2 (question). Row 3 (filters) is filled in by the import; complete it with the topics, the category and the search type.

## Step 2. Extract in a single query

- On trends.google.com, type the first term and add the others with **+ Compare**, all in the same query, with the same country, period, category and search type.
- Download the "Interest over time" chart (time workbook) and the "Interest by subregion" map (region workbook) of that same comparison.
- Record the date and time of the extraction.

## Step 3. Import and choose the term under analysis

- In the Start sheet, click the import button and choose the CSV. The terms appear in the Data sheet headers (columns C to G).
- In the Analysis sheet, choose in **B3** the term under analysis (usually your brand or product). The other analysis sheets (Trend over time, Seasonality, Ranking...) show that term; the **Comparison** sheet always shows all the terms.

## Step 4. Read the Comparison sheet

### Time workbook

| Column | How to read it |
|---|---|
| Average value | Average attention to each term over the whole period |
| Average and change in the last 12 months | Who has gained or lost attention recently |
| Trend (points per year) | Who is growing over the whole period |
| Share in the period / in the last 12 months | Share of search: compare the two to see who is gaining ground |

The line chart shows all the terms over time: look for the months when the lines cross and for peaks that only one term has (its own campaigns or news).

Also compare the **Seasonality** of each term (change the term in Analysis!B3): competitors with different strong months leave windows of opportunity.

**Answer in:** Conclusions, question 7, row 11 (which term has the largest share and which grows most in the last 12 months?). Use questions 1 to 6 and 8 for the term under analysis.

### Region workbook

| Element | How to read it |
|---|---|
| Value of each region | In a comparison, the values of the terms in a region add up to about 100: it is each term's share in that region |
| Estimated share of searches | Each term's share weighted by population: who leads where most people search |
| Matrices by group and by major region | Where each term is strongest; where the gap is small, competition is balanced |

**Answer in:** Conclusions, question 3, row 7 (estimated share of each term; group or major region where the competitor is strongest). In the Summary table, choose the regions to defend, to win and to test.

## Step 5. Conclusions and decisions

Use the comparison to decide:

- **When:** the months in which your term is weaker than the competitor (campaigns to recover) or stronger (to defend).
- **Where:** regions to defend (you lead), to win (the competitor leads by a little) and to test (the competitor leads by a lot).
- **What:** products losing share to others (refresh the range) and products gaining share (feature them).

## Example: what the Nike workbooks show

| Workbook | Main result |
|---|---|
| Time_Companies | Share almost tied over 5 years (Nike 50.8%, Adidas 49.2%), but Adidas moved ahead in the last 12 months (52%) and grows +5.2 points per year against -0.4 for Nike |
| Region_Companies | Estimated share almost equal (Nike 50.7%); Adidas wins in the Alentejo; Lisbon and Porto are tied and concentrate the searches |
| Time_Products | The Air Force has 64% of the share but both models are falling (Air Force -34%, Dunk -45% in the last 12 months) |
| Region_Products | The Air Force dominates in every region; the Dunk is relatively stronger in university cities (Coimbra, Porto, Braga, Évora) |

## Points to watch

- Shares are relative to the terms compared: say which terms were compared every time you quote a share.
- Compare terms of the same type and with the same filters; a brand term and a product term measure different things.
- Terms with very little interest (values of 0 to 3) make the shares unstable.
- The estimated regional share assumes that everyone searches the same amount; confirm with sales or population data.
- Correlation is not causation: a competitor's rise may come from its own campaign, not from your weakness.

Meaning of each sheet and column: [time workbook reference](../reference/Reference_Time.md) and [region workbook reference](../reference/Reference_Region.md).
