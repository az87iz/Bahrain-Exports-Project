# Bahrain Exports and the Reliance on Aluminium, 2020–2022

**Contributors:** Abdulaziz Alhasan and Hassan Ghassan

## Problem Statement
Bahrain's non-oil exports grew 86%, from BD 3.06B in 2020 to BD 5.69B in 2022, but aluminium drove 58% of that growth and rose from 34% to 45% of export value. This reliance is already costly: when aluminium exports fell 18% in the second half of 2022, total exports dropped 7%, even though other goods grew.

## Executive Summary
We analysed 147,612 monthly export records (January 2020 to December 2022), worth BD 13.42B in total, covering 174 destination countries and 5,187 commodity codes. After cleaning the data, we grouped commodities into commodity groups and product sections, then measured growth by product, destination and time period.

Exports grew strongly, but the growth was narrow. Aluminium delivered 58% of the increase from 2020 to 2022, and much of its gain came from a higher value per kg rather than more weight shipped. When aluminium's value per kg fell 29% after May 2022, aluminium exports fell 18% in the second half of the year and pulled total exports down 7%. Other goods grew only 2.6% over the same period, which was not enough to offset the loss.

We recommend scaling the fastest-growing products outside aluminium, monitoring aluminium value per kg every month, and reducing reliance on the United States, which bought about a fifth of aluminium exports in 2021 and 2022.

## Objectives
1. How did total export value and weight change each year and month from 2020 to 2022?
2. Which product sections and commodity groups contributed the largest share of export value growth between 2020 and 2022?
3. How much did aluminium's weight and value per kg change from 2020 to 2022, and how did aluminium and total exports change between the first and second halves of 2022?
4. Which 10 destinations bought the most by export value in 2020–2022, and how did the US share of aluminium exports change each year?
5. Which non-aluminium commodities added the most export value between 2020 and 2022?
6. How did the share of exports going to GCC countries change each year from 2020 to 2022?

## File Directory
| File | Description |
|---|---|
| `README.md` | Project summary (this file) |
| `Bahrain_Exports_Analysis_Project.ipynb` | Data collection, cleaning, analysis, conclusions and recommendations |
| `03-total-export-2019-2022.csv` | Original data from the Bahrain Open Data Portal |
| `exports_clean.csv` | Cleaned data, created by the notebook |
| `Bahrain_Exports__Aluminium_Reliance_2020_2022.pdf` | Presentation slides |
| `images/` | Key charts used in this README |

To reproduce the analysis, put `03-total-export-2019-2022.csv` in the same folder as the notebook and run all cells.

## Data
**Source:** [Bahrain Open Data Portal, Total Export 2019–2022](https://www.data.gov.bh/explore/dataset/03-total-export-2019-2022/table/?disjunctive.month&sort=-n). The file contains monthly export records by commodity and destination. Despite its name, it covers January 2020 to December 2022 only.

**Product sections:** commodity groups were combined into 15 sections using [Foreign-Trade.com's HS code reference](https://www.foreign-trade.com/reference/hscode.htm).

### Data Dictionary (cleaned file)
| Column | Type | Description |
|---|---|---|
| `row_id` | int | Row number in the original file |
| `year` | int | Export year |
| `month` | text | Export month |
| `commodity_no` | int | 8-digit commodity number |
| `commodity` | text | Commodity description (English) |
| `country_code` | text | Destination code |
| `country` | text | Destination name |
| `value_bd` | float | Export value in Bahraini dinars |
| `value_usd` | float | Export value in US dollars |
| `weight_kg` | float | Export weight in kilograms |
| `quantity` | float | Export quantity, measured in `unit` |
| `unit` | text | Unit of measure |
| `date` | date | First day of the export month (engineered) |
| `hs_chapter` | int | 2-digit commodity group, such as 76 for aluminium (engineered) |
| `hs_section` | text | Product section, such as Metals (engineered) |

## Methodology
1. **Data collection:** loaded the CSV with pandas and checked its size, column types, years and months.
2. **Data cleaning:**
   - Dropped the Arabic description column and renamed columns to short names.
   - Filled missing values: Namibia's country code (`NA`, read as missing by pandas), two South Sudan country names, and seven missing commodity descriptions and units.
   - Checked for duplicates (none found).
   - Standardised country names and units to upper case, and merged 16 countries that appeared under two names.
3. **Feature engineering:** created a date from the year and month, a commodity group from the first two digits of the commodity number, and a product section using `pd.cut`.
4. **Exploratory analysis:**
   - Used `groupby` totals and shares by year, month, product section, commodity group, destination and half-year.
   - Calculated value per kg (export value ÷ weight) to separate weight growth from value growth.
   - Left ship and aircraft supplies, unspecified destinations and the Jebel Ali free zone out of country rankings.
5. **Visualisation:** created bar and line charts with pandas, matplotlib and seaborn.

## Key Insights
- **Narrow growth:** exports rose 86% from 2020 to 2022, and aluminium delivered 58% of the increase. Ores (mainly iron ore) delivered a further 19%.
- **Rising reliance:** aluminium's share of export value rose from 34% in 2020 to 45% in 2022. In 2022, aluminium grew 53% while all other goods grew only 4%.
- **Value, not volume:** in 2022, export value rose 21.7% while total weight fell 0.4%. Aluminium's value per kg rose 67% from 2020 to 2022, compared with 47% for its weight.
- **The cost of reliance:** aluminium value per kg peaked at BD 1.47 in May 2022 and fell 29% by December. Aluminium exports fell 18% in the second half of 2022, pulling total exports down 7%.
- **Destinations:** Saudi Arabia (21%), the UAE (12%) and the US (11%) were the largest buyers. The US bought 21% of aluminium exports in 2021 and 2022, up from 12% in 2020.
- **Regional shift:** the GCC share of exports fell from 45% to 38%, because most aluminium is sold outside the region.
- **Growing products:** outside aluminium, the largest gains came from iron ore (BD 516M), aircraft engine parts (BD 122M), processed cheese (BD 109M) and urea (BD 96M).

![Aluminium vs all other goods](images/aluminium_vs_other_goods.png)

![First vs second half of 2022](images/first_vs_second_half_2022.png)

![Growth by commodity group](images/growth_by_commodity_group.png)

## Business Recommendations
| Recommendation | Based on |
|---|---|
| **Scale non-aluminium exports:** grow fast-rising products such as aircraft engine parts, processed cheese and urea | The largest gains outside aluminium |
| **Monitor aluminium value:** track aluminium value per kg and export value every month | The 29% fall after May 2022, and the 7% drop in total exports in late 2022 |
| **Diversify markets:** balance reliance on the US for aluminium with other markets | The US share of aluminium rose from 12% to 21% |

## Limitations
- Only three years are covered, and 2020 was affected by COVID-19, so growth from that year may look unusually strong.
- Value per kg is not a market price, because it also changes with the mix of products.
- Re-exports cannot be separated, and values are not adjusted for inflation.

## Areas for Further Research
- Add 2019 and 2023 onwards to compare 2020–2022 with normal years, and test whether the late-2022 decline continued.
- Compare aluminium value per kg with published aluminium prices.
- Obtain data that separates re-exports from goods made in Bahrain.

## Sources
- Bahrain Open Data Portal: https://www.data.gov.bh/explore/dataset/03-total-export-2019-2022/table/?disjunctive.month&sort=-n
- Foreign-Trade.com HS code reference: https://www.foreign-trade.com/reference/hscode.htm
