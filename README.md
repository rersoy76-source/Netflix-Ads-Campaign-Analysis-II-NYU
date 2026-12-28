# Netflix Ads Campaign Analysis II | Instagram vs. TikTok

**Which channel should receive the next advertising dollar?** In this 2025 Workintech case study, TikTok generated $309,635 more attributed revenue than Instagram while spending $114,000 less. That makes TikTok a candidate for a controlled budget increase.

[Download the Excel workbook](./Netflix-Ads-2025.xlsx) and open **SUMMARY** for the side-by-side comparison. The project extends [the Instagram analysis in Part I](https://github.com/rersoy76-source/Netflix-Ads-Performance-Analysis-I-NYU).

## Annual performance

| Metric | Instagram | TikTok |
|---|---:|---:|
| Ad spend | $624,905 | $510,905 |
| Impressions | 20,736,514 | 25,126,402 |
| Clicks | 418,340 | 527,974 |
| Cost per click | $1.49 | $0.97 |
| Cost per 1,000 impressions | $30.14 | $20.33 |
| Conversions | 7,777 | 9,870 |
| Cost per conversion | $80.35 | $51.76 |
| Attributed revenue | $1,213,255 | $1,522,890 |
| Return on ad spend | 1.94× | 2.98× |

## Why the busiest month earned less

December led both channels in spending and conversions. Instagram also earned its highest revenue that month. TikTok's revenue peaked in July.

| TikTok | July | December |
|---|---:|---:|
| Conversions | 909 | 1,034 |
| Revenue per conversion | $156.45 | $128.49 |
| Revenue | $142,209 | $132,858 |
| Return on ad spend | 3.12× | 2.34× |

TikTok generated 125 fewer conversions in July, yet earned $9,351 more. Higher revenue per conversion outweighed the difference in volume. October delivered the highest TikTok return at 3.22×.

## Budget test

Gradually raise TikTok's share from 45% toward 60% in a test group. Keep total spend fixed and retain the current mix in a comparable control group. Compare incremental revenue, cost per conversion and revenue per conversion before expanding the test. Historical channel averages alone cannot predict the return on additional spend.

## Method and checks

- Built in Google Sheets using the Workintech training dataset. Each channel has 365 distinct daily observations in 2025.
- Grouped daily records by month with MONTH and SUMIF. Used INDEX, MATCH and VLOOKUP to return the metrics for each peak revenue month.
- Calculated annual ratios from totals. For example, ROAS equals total attributed revenue divided by total spend. It does not measure profit.
- Checked the annual totals against both daily source tabs and the monthly tables.

This educational exercise uses course data and makes no claims about Netflix's actual advertising results.
