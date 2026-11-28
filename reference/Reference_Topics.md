# Sheet and column reference: related topics

*Reference for the [Topics_Top.xlsm](../workbooks/Example/Term/Topics_Top.xlsm) workbook.*

Reference document

This reference describes all the sheets and columns in the workbook: what they contain, where the values come from, what has to be filled in and how the results are calculated. For the step-by-step route and the instructions for use, use the [step-by-step guide](../guides/Guide_Topics.md).

## Colour code

| Colour | Meaning | What to do |
|---|---|---|
| Dark blue header | Google Trends data or classification | See the colour of the cells below |
| Medium blue header | Calculated columns (reliability, gain, quadrant...) | Do not change |
| Yellow cells | Input by the user | Choose from the drop-down list or type |
| Light green cells | Formula | Do not change |
| Grey header (hidden columns) | Auxiliary columns that sort the rankings | Do not change or delete |

## Workbook map

| Sheet | What it is for | Action |
|---|---|---|
| Start | CSV import button and loaded data | Import |
| Data | One row per topic: Google Trends data, classification and calculated columns | Fill in |
| Analysis | Summary: indicators, highlights and index of the analysis sheets | Read |
| Matrix | Interest x growth quadrants and scatter chart | Read |
| Reliability | Interest by reliability level (robustness of the analysis) | Read |
| Classification | Weight and trend of each type of entity | Read |
| Relationship | Competitive map: own brand, competitors, substitutes, channels... | Read |
| Growth | Top 10 by change | Read |
| Contribution | Top 10 by estimated interest gained | Read |
| Emerging | Breakouts and changes above the threshold | Read |
| Decline | Top 10 largest declines | Read |
| Competitors | Direct competitors and substitutes, by interest | Read |
| Conclusions | Interpretation questions and summary table | Fill in (all the answers) |
| AUX | Lists with descriptions, quadrants and parameters | Adapt to the context (lists and thresholds) |

## Initial state (workbook without data)

| Sheet | Before importing | Filled in when |
|---|---|---|
| Start | C9: "(no data yet: use the button above)"; C10 to C14 blank | Importing the CSV |
| Data | Rows 2 to 51 empty (the formulas remain); row 53: "no data imported yet" | Importing (Google Trends data) and classifying (yellow columns) |
| Analysis | Row 2: "no CSV has been imported yet"; indicators at 0 or blank; highlights blank | Importing; the classification and relationship indicators require classifying |
| Matrix, Reliability, Growth, Contribution, Emerging, Decline | Tables at 0 or empty; charts without points | Importing (calculated without classification) |
| Classification, Relationship, Competitors | Categories with 0 topics; Competitors empty | Classifying the Topic classification and the Relationship with the brand |
| Conclusions | Blank answers | Importing (filters and date) and answering |

## Start sheet

**"Choose related topics CSV..." button:** imports a searched_with_top-searches_topics_...csv (Top list) or searched_with_rising-searches_topics_...csv (Rising) file. It rejects, with a message, queries, interest over time or interest by region CSV files. It imports every topic in the CSV, up to 50 (the capacity of the Data sheet). The type Google gives the topic stays in the name, in brackets (e.g. Alien (Law)).

| Cell | Content | Source |
|---|---|---|
| C9 File | Name of the imported CSV | Import |
| C10 List | Top or Rising (read from the file name) | Import |
| C11 No. of topics | Topics imported (all those in the CSV, maximum 50) | Import |
| C12 Region; C13 Period | Read from the file name | Import |
| C14 Imported on | Date and time of the import | Import |

When opening the workbook, click "Enable Content". If the red blocked-macros bar appears: close, right-click the file > Properties > Unblock > OK, and open it again. The import replaces the topics and deletes the classification: save a copy before importing another CSV.

## Data sheet

**Layout:** row 1 with the headers; rows 2 to 51 with the topics; row 53 with the source (file, list, region and period). Columns M to T are auxiliary and hidden.

| Col. | Header | Source / input | Meaning and calculation |
|---|---|---|---|
| A | No. | Import | Order of the topic in the CSV. |
| B | Topic | Import | Name of the topic, with Google's type in brackets when there is one (helps to classify and to spot homonyms). |
| C | Interest (0-100) | Import | Relative interest; 100 is the most searched topic in the list. It is not the number of searches. |
| D | Change (%) | Import | Growth compared with the previous period of the same length. Blank when Google indicates a Breakout. |
| E | Topic classification | Drop-down list (AUX A) | Type of entity: company, brand, product, person, event, place, problem... |
| F | Relationship with the brand | Drop-down list (AUX D) | The topic's role relative to the reference brand: own, competitor, substitute, complement, channel, context or unrelated. |
| G | Reliability | Formula | High if interest is 5 or more; Medium if 2 to 4; Low if 0 to 1 (thresholds in AUX). |
| H | Interest in the previous period (estimated) | Formula | Interest / (1 + change). Approximation: blank if there is no change. |
| I | Interest gained (points) | Formula | Current interest minus the estimated previous one: the topic's contribution to growth. |
| J | Quadrant | Formula | High or low interest (threshold 5) x growing or not (positive change or breakout). |
| K | Breakout | Formula | Breakout when Google's note indicates one. |
| L | Notes | Type | Justifications. The import writes the Breakout here: do not delete that note. |
| M | Auxiliary (include) | Formula (hidden) | 1 if the row has a topic; counts for all the analyses. |
| N to R | Auxiliary (sorting, competitors, gain, emerging, decline) | Formulas (hidden) | Values that sort the rankings in the Growth, Competitors, Contribution, Emerging and Decline sheets. |
| S, T | Auxiliary (matrix X, Y) | Formulas (hidden) | Coordinates of the matrix chart: interest (minimum 0.5) and change (maximum at the AUX limit). |

## Analysis sheet (summary)

It updates itself. Three blocks: 16 indicators, highlights (the first place in each analysis, with a link to the sheet) and the index of the analysis sheets. In each analysis sheet, the "Back to the summary" link returns here.

| Indicator | Calculation | How to read it |
|---|---|---|
| No. of topics analysed | Topics in the Data sheet | Maximum 50. |
| Topics classified | Topics with a classification | Should equal the number of topics. |
| Total interest | Sum of the interest | Basis for the percentages. |
| Concentration in the top 3 | Interest of the top 3 / total | High = subject dominated by a few entities. |
| Average change | Average of the changes | Distorted by extreme values. |
| Median change | Middle value of the changes | More representative with extreme values. |
| Interest-weighted change | Sum(interest x change) / interest | Large topics weigh more. |
| Breakouts | Topics with a Breakout | Strong signals of novelty (check the reliability). |
| Growing / declining topics | Change > 0 (or Breakout) / < 0 | Balance of the trend. |
| Competitors and substitutes | Topics with those two relationships | Requires the Relationship column to be filled in. |
| Emerging signals | Topics in the Emerging quadrant | Little interest, growing. |
| Low-reliability topics | Topics with an interest of 0 to 1 | Only useful as leads. |
| % of interest with high reliability | Interest of the high-reliability topics / total | How much of the analysis rests on solid data. |
| Classification with the largest gain | Largest gain in the Classification sheet | Type of entity that explains most of the growth. |
| Estimated interest gained | Sum of the gains (points) | Does not include the topics with a Breakout. |

## Analysis sheets

All have the title in row 1, the link to the summary in row 2, a "how to read" sentence in row 3, the table from row 5 (sortable with the arrow in the header) and the charts on the right. The tables by category (Classification and Relationship) use these columns:

| Table column | Calculation |
|---|---|
| No. of topics | Topics in the Data sheet with that category |
| Total interest; % of interest | Sum of the interest; the category's interest / total |
| Average change; median | Average and middle value of the category's changes |
| Interest-weighted change | Sum(interest x change) / the category's interest |
| Estimated gain (points) | Sum of the category's interest gains |
| No. growing | Topics with a positive change or a breakout |

### Matrix

**Table:** Quadrant, No. of topics, Total interest, % of interest, Estimated gain and Reading (four rows).

**Charts:** Scatter of all the topics (interest on the horizontal axis, on a logarithmic scale; change on the vertical axis; the axes cross at the interest threshold and at a change of 0) and % of interest by quadrant.

**How to read it:** Established and growing: core that is still gaining strength. Emerging: weak signal, validate. Established, stable or declining: defend or monitor. Marginal: secondary. Topics with an interest of 0 appear at 0.5; Breakouts and changes above 500% are capped at the limit.

### Reliability

**Table:** Reliability (High, Medium, Low), No. of topics, Total interest, % of interest, Median change and Reading.

**Charts:** % of interest and number of topics by reliability.

**How to read it:** Many low-reliability topics mean many fragile conclusions: they are leads to validate.

### Classification

**Table:** The nine columns by category, with a Total and the number of topics without a valid classification.

**Charts:** % of interest, estimated gain and weighted change by classification.

**How to read it:** Compare the weight (% of interest) with the dynamics (gain and change).

### Relationship

**Table:** The nine columns by relationship with the brand, with a Total.

**Charts:** % of interest, estimated gain and weighted change by relationship.

**How to read it:** Weight of the own brand relative to competitors and substitutes; complements and channels suggest partnerships and distribution.

### Growth

**Table:** Top 10 by change (Breakouts first): rank, topic, change, interest, reliability, classification and relationship.

**Charts:** Change of the 10 topics (above 500% capped at the limit).

**How to read it:** Always read the change together with the reliability.

### Contribution

**Table:** Top 10 by estimated gain: rank, topic, gain, interest, estimated previous interest, change and classification.

**Charts:** Estimated gain in points.

**How to read it:** It shows who explains the growth in points, not in %.

### Emerging

**Table:** Topics with a Breakout or a change of 100% or more (threshold in AUX): rank, topic, change, interest, reliability, classification and relationship.

**Charts:** Change of the emerging signals.

**How to read it:** Weak signals: follow and validate them in other sources before deciding.

### Decline

**Table:** Top 10 largest declines: rank, topic, change, interest, gain, reliability and classification; below, the number and total interest of the declining topics.

**Charts:** Change of the declining topics.

**How to read it:** A decline in a large topic (e.g. a competitor) weighs more than in a marginal association.

### Competitors

**Table:** Topics with the relationship "Direct competitor" or "Indirect competitor or substitute", by interest: rank, topic, relationship, interest, change and classification.

**Charts:** Interest of the competitors and substitutes.

**How to read it:** Empty until the Relationship column is filled in.

## Conclusions sheet

Rows 2 to 15: Question and Answer (yellow), with 14 questions: 2 marketing question; 3 filters and 4 date and time (filled in by the import, to be completed); 5 Matrix; 6 Reliability; 7 Classification; 8 Relationship; 9 Growth; 10 Contribution; 11 Emerging; 12 Decline; 13 Competitors; 14 complements, channels, people and events; 15 main limitation. Rows 17 to 23: Synthesis table (Evidence; Interpretation; Decision or action), with 5 yellow rows. The 11 analysis questions are numbered from 1 to 11 (rows 5 to 15). This is the sheet where all the questions are answered; the step-by-step guide gives the number and row of each question.

## AUX sheet: lists and parameters

The lists and parameters in this sheet should be changed to suit the context of the analysis (see the "Adapt the AUX sheet to the context" box in the step-by-step guide). Up to 20 classifications and 10 relationships; the relationships in rows 3 and 4 (direct competitor and substitute) keep their position and meaning, and the quadrants are not changed.

Each list appears only once, with the description in the next column. To add an option, enter it in the list's column, after the last one and without blank rows; the description is optional.

### Topic classification (columns A:B)

| Option | Description and examples |
|---|---|
| Company | Company or business group (e.g. Nike, Decathlon, Google) |
| Brand | Brand or sub-brand (e.g. Jordan, Converse) |
| Product | Specific product (e.g. running trainers, iPhone) |
| Product category | Type or family of products (e.g. sports footwear, tea) |
| Product model | Specific model or version (e.g. Air Max 90) |
| Service | Service that can be hired (e.g. home delivery, gym) |
| Shop / retailer | Physical or online shop, chain or marketplace |
| Person | Well-known person: athlete, influencer, founder |
| Organisation / institution | Club, association, public body, university |
| Event | Competition, fair, campaign, retail date |
| Place | Country, city or region |
| Sport / activity | Activity practised (e.g. running, yoga) |
| Software / app | Program, app or digital platform |
| Website / media | Website, social network, newspaper, TV channel or podcast |
| Ingredient / material | Component, ingredient or material |
| Problem / need | Consumer problem, symptom or need |
| Concept / theme | General subject or idea |
| Other | Does not fit any of the above |

### Relationship with the brand (columns D:E)

| Option | Description |
|---|---|
| Own brand | The brand itself, its products or people linked to it |
| Direct competitor | A brand that sells the same type of product to the same audience |
| Indirect competitor or substitute | A different product or solution that meets the same need |
| Complementary product | Used together with it: partnership or cross-selling |
| Channel or retailer | Where the subject is sold or promoted |
| Market context | Event, place, concept or trend that frames the demand |
| Unrelated | No useful link to the business (e.g. a homonym) |

### Quadrants (G:H) and parameters (J:K)

| Parameter | Value | Effect |
|---|---|---|
| High interest threshold | 5 | High reliability and boundary of the established quadrants |
| Medium interest threshold | 2 | Boundary between medium and low reliability |
| Minimum change for an emerging signal | 100% | Which topics go into the Emerging sheet |
| Change limit in the matrix chart | 500% | Maximum value drawn in the change charts |

> **Points to watch when interpreting**
>
> Interest is relative to the most searched topic in the list: do not compare values between extractions. With an interest of 0 to 1 the changes are unstable: they are leads, not conclusions.
>
> In the Rising list almost all topics grow. The gain does not include the topics with a Breakout. The classification is an interpretation by the analyst.

Reference for the November 2026 version of the workbook.
