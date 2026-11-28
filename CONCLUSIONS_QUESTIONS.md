# Questions in each workbook's Conclusions sheet

List of the questions in the Conclusions sheet of the Excel workbooks in the [workbooks/Example/Term](workbooks/Example/Term) folder. In all the workbooks, rows 2 to 4 are the extraction record (not numbered): the marketing question, the filters used and the date and time of the extraction. Rows 3 and 4 are filled in by the import and completed by the user. The analysis questions are numbered from 1 and start in row 5.

## Interest over time
Workbook: [`Time_Company.xlsm`](workbooks/Example/Term/Time_Company.xlsm). 9 questions (rows 5 to 13).

**Extraction record**

- Row 2: Marketing question (e.g. is interest in brand X growing? In which months is it highest?)
- Row 3: Filters used (term or topic, country, period, category, search type)
- Row 4: Date and time of the extraction

**Analysis questions**

| No. | Row | Question |
|---|---|---|
| 1 | 5 | Analysis: is interest growing, stable or falling? (trend and change in the last 12 months, etc.) |
| 2 | 6 | Trend over time: is the 12-month moving average rising, stable or falling (start and end)? In which months was the value furthest above and below it? |
| 3 | 7 | Annual: which year had the highest average value and what was the change vs the previous year? (flag the incomplete years) |
| 4 | 8 | Seasonality: in which months is interest highest and lowest? Why (launches, Christmas, holidays, back to school)? |
| 5 | 9 | Peaks: do the largest peaks repeat every year (seasonal) or are they one-offs (events)? |
| 6 | 10 | Before and after: choose a single event for the company (launch, campaign or news). What effect did it have on interest? (date, no. of months compared and change; does the same rise happen in other years?) |
| 7 | 11 | Comparison (only with several terms): which term has the largest share and which grows most in the last 12 months? |
| 8 | 12 | Forecast: what interest is forecast for the next 12 months and in which months? Which method had the smaller error in the check and how reliable is the forecast? |
| 9 | 13 | Main limitation of the analysis |

**Summary: marketing calendar (3 to 5 rows)** (title in row 15, header in row 16, rows 17 to 21 to fill in): Period (months or dates); Evidence (seasonality, peaks, trend); Action (campaign, content, budget).

## Interest by region
Workbook: [`Region_Company.xlsm`](workbooks/Example/Term/Region_Company.xlsm). 5 questions (rows 5 to 9).

**Extraction record**

- Row 2: Marketing question (e.g. in which regions of Portugal does brand X attract most interest?)
- Row 3: Filters used (term or topic, country and map level, period, category, search type)
- Row 4: Date and time of the extraction

**Analysis questions**

| No. | Row | Question |
|---|---|---|
| 1 | 5 | Ranking: which are the 3 regions with the most interest (Value) and the 3 with the largest estimated weight of searches? Why are they not the same? |
| 2 | 6 | Groups and Major regions: which group and which major region stand out? How many points is the difference? |
| 3 | 7 | Comparison (only with several terms): what estimated share does each term have? In which group or major region is the competitor strongest? |
| 4 | 8 | What factors may explain the differences (population, income, tourism, shops)? How could we confirm them? |
| 5 | 9 | Main limitation of the analysis |

**Summary: priority regions (3 to 5 rows)** (title in row 11, header in row 12, rows 13 to 17 to fill in): Region or group; Evidence (value, estimated weight of searches, group); Decision (priority, message, channel).

## Related topics
Workbook: [`Topics_Top.xlsm`](workbooks/Example/Term/Topics_Top.xlsm). 11 questions (rows 5 to 15).

**Extraction record**

- Row 2: Marketing question (e.g. which competitors and associations appear in searches about brand X in Portugal?)
- Row 3: Filters used (term or topic, reference brand, region, period, category, search type, list)
- Row 4: Date and time of the extraction

**Analysis questions**

| No. | Row | Question |
|---|---|---|
| 1 | 5 | Matrix: which topics form the established core and which are emerging? |
| 2 | 6 | Reliability: what part of the analysis rests on solid data? Which topics need confirmation? |
| 3 | 7 | Classification: which types of entity dominate the subject? Which are gaining weight? |
| 4 | 8 | Relationship: what is the brand's weight relative to competitors and substitutes? Who is growing? |
| 5 | 9 | Growth: what opportunities appear? Which are reliable enough to act on? |
| 6 | 10 | Contribution: which topics explain most of the subject's growth? |
| 7 | 11 | Emerging: which emerging signal is worth validating? How (Google Ads, another extraction, social media)? |
| 8 | 12 | Decline: which associations are losing relevance? Are there risks or opportunities in this decline? |
| 9 | 13 | Competitors: which are the main competitors and substitutes? Are they gaining or losing interest? |
| 10 | 14 | Which complementary products, channels, people or events appear? (partnerships, distribution, communication) |
| 11 | 15 | Main limitation of the analysis (e.g. reliability, type of list, period, manual classification, thresholds changed in AUX) |

**Summary: synthesis (3 to 5 rows)** (title in row 17, header in row 18, rows 19 to 23 to fill in): Evidence (what the workbook shows); Interpretation; Decision or action.

## Related queries
Workbook: [`Queries_Top.xlsm`](workbooks/Example/Term/Queries_Top.xlsm). 8 questions (rows 5 to 12).

**Extraction record**

- Row 2: Marketing question (e.g. which keywords should we use to attract customers to brand X in Portugal?)
- Row 3: Filters used (term or topic, own brand and competitors, region, period, category, search type, list)
- Row 4: Date and time of the extraction

**Analysis questions**

| No. | Row | Question |
|---|---|---|
| 1 | 5 | Intent: which intent dominates? What type of content or action does this suggest? |
| 2 | 6 | What they seek: which themes concentrate the interest? (dominant associations) |
| 3 | 7 | Tail: are there mid-tail or long-tail queries with enough interest to work on? |
| 4 | 8 | Growth: which queries are emerging opportunities? Which queries are losing interest? |
| 5 | 9 | Brand: what is the weight of the own brand relative to competitors and to non-brand queries? |
| 6 | 10 | Opportunities: which three queries would you choose to work on first (Vol/m, volume and KD)? Why? |
| 7 | 11 | Groups: which group of queries has the most weight after combining the variants? |
| 8 | 12 | Main limitation of the analysis (e.g. low interest, estimated volume, type of list, manual classification) |

**Summary: chosen keywords (3 to 5 rows)** (title in row 14, header in row 15, rows 16 to 20 to fill in): Keyword; Intent; Volume (actual or estimated); Action (SEO, content, Google Ads).
