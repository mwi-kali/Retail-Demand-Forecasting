# Data sources

## FreshRetailNet-50K sample (`freshretailnet_sample.csv.gz`)

| | |
|---|---|
| File | `data/freshretailnet_sample.csv.gz`, 30,846 rows and 12 columns, 186,906 bytes gzipped (2,904,132 bytes of CSV with LF line endings), committed |
| Source | Hugging Face, https://huggingface.co/datasets/Dingdong-Inc/FreshRetailNet-50K, both splits (`train`, 4,500,000 rows, and `eval`, 350,000 rows). Technical report at https://arxiv.org/abs/2505.16319 |
| What it is | Daily sales of 50,000 store and product series of fresh groceries from 898 stores in 18 Chinese cities, March 28 to July 2, 2024, with hourly stock status, the discount rate, holiday and promotion flags and weather, published by the retailer Dingdong |
| Terms | CC BY 4.0, as the dataset card states. Copying, sharing and adapting are allowed, commercially too, with credit to the creators, a link to the licence and a note of the changes. The dataset is not gated |
| Attribution | `FreshRetailNet-50K` by Dingdong-Inc (Yangyang Wang, Jiawei Gu, Li Long, Xin Li, Li Shen, Zhouyu Fu, Xiangjun Zhou, Xu Jiang), CC BY 4.0. The committed file is a subset of six stores with every product sold there, with the columns renamed and mapped as described below |
| Accessed | August 8, 2025, the dataset card and licence read and both splits downloaded the same day |
| SHA 256 | `e0106a7d1108eaf4fa59918b21896f87549f5c8d35ea0587c33a6454819a65ed` |

Only a sample is committed, because the full data takes about 115 MB as parquet, far above the 2,048 KB limit of the pre-commit hook. Two cities were drawn at random among those with at least three stores, then three stores at random in each (seed 0), and every product those six stores sell was kept for all 97 days. The result is city_11 and city_14, with 318 store and product series and 147 products. Because the cities were drawn at random, the sample does not represent the largest city, which holds 32.3% of all stores. The licence allows redistribution with the credit above, and the same credit applies to anyone who reuses the committed file.

### Columns

The column names follow the hierarchy of M5, so FreshRetailNet's cities sit where M5 has states and its subcategories where M5 has departments. The notebooks show the two as city and subcategory.

| Column | FreshRetailNet field | Meaning | Use in the notebooks |
|---|---|---|---|
| `date` | `dt` | the day, March 28 to July 2, 2024 | the time index |
| `series_id` | | the product in the store, such as `product_0_store_531` | the bottom series of the hierarchy |
| `item_id` | `product_id` | the product | the product levels |
| `state_id` | `city_id` | the city | the city levels and a model input |
| `store_id` | `store_id` | the store | the store levels and a model input |
| `cat_id` | `first_category_id` | the first level category | the category levels and a model input |
| `dept_id` | `second_category_id` | the subcategory, nested in the category | the subcategory levels and a model input |
| `sales` | `sale_amount` | units sold that day, multiplied by a coefficient the publisher does not give, so units are relative | the target |
| `price` | `discount` | the discount rate, 1.0 at full price, empty where the source records 0 (288 rows) | a model input on the day forecast, and the weights of WRMSSE |
| `snap` | `activity_flag` | 1 on a promotion day, otherwise 0 | a model input on the day forecast |
| `event` | `holiday_flag` | `National` on a flagged day, otherwise `none` | a model input on the day forecast and the next day |
| `stockout_hours` | `stock_hour6_22_cnt` | opening hours between 6 in the morning and 10 at night (16 hours) with the product out of stock | the analysis of empty shelves only, never a model input, since it is known only after the day |

The discount rate, the promotion flag and the holiday flag are read on the day being forecast, on the assumption that a retailer plans those ahead. With no prices in FreshRetailNet, the WRMSSE weights are units times the discount rate instead of revenue. The hourly sales, the hourly stock status and the weather are left out.

### Data audit

The figures come from the first cells of the exploratory notebook. The full data column comes from an audit of both splits, stored in the notebook as constants so that the sample alone is enough to run it.

| Check | Full data | Sample |
|---|---:|---:|
| Store and product series | 50,000 | 318 |
| Cities, stores and products | 18, 898 and 865 | 2, 6 and 147 |
| Days | 97 | 97 |
| Store product days with zero sales | 4.44% | 5.01% |
| Days with at least one hour out of stock | 44.03% | 43.66% |
| Days out of stock all 16 hours | 4.01% | 4.78% |
| Days with the promotion flag | 37.49% | 34.95% |
| Weekend days flagged as holidays | 96.4% | |
| Weekdays flagged as holidays | 8.7% | |

The sample matches the full data within a few points on every share. Every series has all 97 days, no sale is negative and no series changes its store, product or category. The last 7 days are the publisher's `eval` split, and the last scored week of the backtest is exactly that week. Because the holiday flag marks nearly every weekend day, it mostly repeats the weekday.

### What the data cannot show

On a day with an empty shelf, sales record what was on the shelf, which can be less than what shoppers wanted. 78.7% of the sample's zero sale days had the shelf empty all day. Days with one to four empty hours sold more than fully stocked days, which fits products that sold out on strong days. Every forecast here is therefore a forecast of sales and understates demand where stockouts repeat.

The data covers 97 days of spring and early summer 2024 from one Chinese retailer of perishable groceries, with no yearly season, no prices, encoded identifiers and no store attributes. No African retailer is in it. Discounts and promotions go with higher sales, but a retailer may set discounts when stock is high and demand is expected to be strong, so nothing here shows what changing a discount would do.

## Stored FreshRetailNet backtest (`backtest_freshretailnet.json`)

| | |
|---|---|
| File | `data/backtest_freshretailnet.json`, 37,940 bytes with LF line endings, committed |
| What it is | The results of the full backtest on the committed sample, one calibration week (cutoff June 4, 2024) and three scored weeks (cutoffs June 11, 18 and 25, 2024), with seed 0, a 7 day horizon and rolling windows of 7, 14 and 28 days. The run took 208.9 s on a laptop CPU with 3 threads |
| Contents | the cutoffs, the WRMSSE of each reconciliation method on the calibration week and the method shipped (`mint_shrink`), WAPE for every method and level overall and per week, the headline of each level against the strongest baseline with a bootstrap interval, WRMSSE per method, level and week, the weekly store x subcategory errors, interval coverage and pinball loss, the demand classes, permutation importance, the MinT shrinkage per week and the seconds per week of each method |
| SHA 256 | `9ca0d505773c8f4ad9ffda4f904eecf9a1376b26bc563a09d1683bdb30d478a8` |

Being derived from the committed sample, the file falls under the same CC BY 4.0 credit. The full backtest takes three and a half minutes, which is why the notebooks read its results and refit the models only where a section needs forecasts. Where a notebook recomputes a stored number from the sample, the baselines match to the four decimals the file keeps. The refit of the model in the reconciliation notebook differs from the stored WAPE by up to 0.0065, because the stored run used a newer release of scikit-learn than the one pinned here.

## Stored M5 metrics (`backtest_m5.json`)

| | |
|---|---|
| File | `data/backtest_m5.json`, 39,237 bytes with LF line endings, committed |
| Source of the sales | Kaggle competition `m5-forecasting-accuracy` (2020), organized by the University of Nicosia's Makridakis Open Forecasting Center with data from Walmart, https://www.kaggle.com/competitions/m5-forecasting-accuracy/data |
| What the sales are | Daily unit sales of 3,049 Walmart products in 10 stores in California, Texas and Wisconsin, January 29, 2011 to May 22, 2016, with a calendar of events and SNAP days and weekly shelf prices |
| Slice behind the metrics | stores CA_1, TX_1 and WI_1 (one per state) x 200 items drawn at random with seed 0 x the last 730 days (May 24, 2014 to May 22, 2016), 600 item and store series of which 61.5% of days have zero sales |
| Backtest | one calibration fold and three scored folds of 28 days (cutoffs January 31, February 28, March 27 and April 24, 2016), rolling windows of 7, 28 and 91 days, a residual window of 182 days, and a run of 925 s |
| Terms | The competition rules, https://www.kaggle.com/competitions/m5-forecasting-accuracy/rules, limit the data to competition, academic and non commercial use and forbid entrants to redistribute it or make it available to anyone outside the competition |
| Accessed | Rules read on August 8, 2025 |
| SHA 256 | `f1a74b7a1bd04075f913f253dc26510dc50224cdd62277c03219431c7f9d0294` |

Because the rules forbid sharing the sales, the backtest ran on a machine with the Kaggle files and an account that accepted the rules, and only its metrics are committed. The file holds the same tables as the FreshRetailNet file, metrics and error tables (WAPE, WRMSSE, coverage, pinball loss, errors in units, timings) with no sales of any item. One descriptive figure stays in it, the mean weekly units of a store and department in the slice (256), to give the errors in units a scale. The organizers' GitHub repository has no licence file, and a copy on Zenodo labeled CC BY 4.0 credits Kaggle as creator, so neither is relied on.

Each state holds one store in the slice, so the state and store levels are the same series, and so are the crossings of the two. The file scores all twelve levels as M5 does, though only eight of the twelve are distinct. Every M5 number in the notebooks is read from this file and none can be recomputed from the repository. Walmart's data is American, from 2011 to 2016, and its prices, SNAP days and events have American effects.

## Citations

```text
Wang, Y. et al. (2025). FreshRetailNet-50K: A Stockout-Annotated Censored Demand Dataset for Latent Demand Recovery and Forecasting in Fresh Retail. arXiv:2505.16319

Makridakis, S., Spiliotis, E. & Assimakopoulos, V. (2022). M5 accuracy competition: Results, findings, and conclusions. International Journal of Forecasting 38(4), 1346-1364
```

## Looked at and not used

* Iowa Liquor Sales is CC BY 4.0 and has years of history, but `data.iowa.gov` sets `ai-train=no`. It would be the next choice for a longer history.
* UCI Online Retail II is CC BY 4.0 but has one online seller and no stores.
* The Dominick's data from the Kilts Center is restricted by its owner to academic research.
* Corporación Favorita and Store Sales carry the same clause against redistribution as M5, and VN1 states no licence.
* No open point of sale data from a Kenyan or other African retailer could be found.
