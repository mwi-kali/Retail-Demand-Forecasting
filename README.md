# Retail Demand Forecasting

The notebooks forecast daily sales of fresh groceries at every level of a store hierarchy and reconcile the store, product and total forecasts so the sums agree. A gradient boosting model has to beat the simple rules a planner already uses by more than the noise. Next week is then forecast for a few example products, and the whole comparison is repeated on a slice of Walmart's M5 benchmark. No open point of sale data from a Kenyan or other African retailer could be found, so the numbers describe a Chinese fresh food retailer and Walmart, and only the method carries over.

![Python](https://img.shields.io/badge/python-3.12%20%7C%203.13-blue)

## The question

Where in the hierarchy should a planner trust a model, and where is the simple rule enough? Buying works at product level, replenishment at store and subcategory level and finance at store and company level. When each team forecasts its own level, the numbers do not add up. Several smaller questions sit under the main one. How noisy is each level, and how hard is the average of the last four same weekdays to beat? How far apart are forecasts made separately at each level, and which levels pay when reconciliation makes the levels agree? What does a fitted model say about next week for a few products whose discount or promotion is about to change? With two years of history and a 28 day horizon, does the model win at more levels than on 97 days of fresh food? Do the 80% and 95% ranges hold at every level and on every weekday? For items that sell on few days, is a model worth its cost against Croston style methods?

## The data

`data/freshretailnet_sample.csv.gz` is a sample of FreshRetailNet-50K, daily sales of fresh groceries from a Chinese retailer, published under CC BY 4.0. The sample holds every product of six stores in two cities, 318 store and product series over the 97 days from March 28 to July 2, 2024, 30,846 rows in all. The publisher normalized the sales, so units are relative. The file also holds the discount rate, a promotion flag, a holiday flag and the number of opening hours each product was out of stock. 43.7% of store product days had the shelf empty for at least an hour, so every forecast here is a forecast of sales and not of demand.

`data/backtest_freshretailnet.json` holds the results of the full FreshRetailNet backtest, one calibration week (cutoff June 4, 2024) and three scored weeks (cutoffs June 11, 18 and 25), with every method scored at every level. The three week figures in the notebooks come from these stored results, and the models are refit on the committed sample wherever a section needs forecasts. `data/backtest_m5.json` holds only the metrics of the same backtest run on 600 Walmart item and store series from M5 (stores CA_1, TX_1 and WI_1, 200 items, 730 days to May 22, 2016, one calibration fold and three scored folds of 28 days). M5's competition rules forbid sharing the sales, so no M5 sales are in the repository and every M5 number is read from that file. [DATA_SOURCES.md](DATA_SOURCES.md) covers the sources and terms, what each column means, how the sample was drawn and the audit of each file.

## Results

The hierarchy has twelve levels, the total, the city, the store, the category, the subcategory, the crossings of those levels, the product, product x city and product x store. Of its 1,068 series, 654 are distinct. The model is direct histogram gradient boosting with a Poisson loss, one count model on the product nodes and one aggregate model on sales scaled by each node's recent level. The shipped forecast is that model reconciled with MinT and a shrunk covariance, the method with the lowest WRMSSE on the calibration week. WAPE is the sum of absolute daily errors over the sum of sales, pooled over series and the three scored weeks, and lower is better.

The Exploratory Data Analysis notebook sets the noise of each level beside the stored results.

| Level | Series | Median coefficient of variation | Same weekday mean WAPE | Shipped model WAPE |
|---|---:|---:|---:|---:|
| Total | 1 | 0.175 | 0.068 | 0.048 |
| City | 2 | 0.205 | 0.082 | 0.067 |
| Store | 6 | 0.228 | 0.113 | 0.097 |
| Category | 21 | 0.309 | 0.145 | 0.126 |
| Subcategory | 41 | 0.363 | 0.181 | 0.152 |
| City x category | 38 | 0.357 | 0.172 | 0.154 |
| City x subcategory | 66 | 0.413 | 0.212 | 0.183 |
| Store x category | 96 | 0.452 | 0.227 | 0.207 |
| Store x subcategory | 152 | 0.484 | 0.277 | 0.246 |
| Product (all stores) | 147 | 0.466 | 0.291 | 0.250 |
| Product x city | 180 | 0.476 | 0.324 | 0.282 |
| Product x store | 318 | 0.520 | 0.391 | 0.349 |

The model beats the average of the last four same weekdays at every level, by 0.015 to 0.042, and each level's WAPE follows its noise with a rank correlation of 0.97. A WAPE therefore means little except next to a baseline at the same level. The four week rule is also not the strongest baseline. The M5 Accuracy notebook reads the strongest baseline of each level in hindsight (the one with the lowest WAPE on the scored weeks themselves) and recomputes the baseline a calibration week would have picked.

| Level | Strongest baseline in hindsight | Its WAPE | Shipped model WAPE | Baseline picked on the calibration week | Its WAPE |
|---|---|---:|---:|---|---:|
| Total | ETS | 0.0468 | 0.0477 | 28 day moving average | 0.1003 |
| City | ETS | 0.0604 | 0.0669 | same weekday mean | 0.0818 |
| Store | ETS | 0.0981 | 0.0970 | same weekday mean | 0.1132 |
| Category | ETS + SBA | 0.1215 | 0.1262 | ETS + SBA | 0.1215 |
| Subcategory | ETS + SBA | 0.1510 | 0.1515 | ETS + SBA | 0.1510 |
| Product x store | ADIDA | 0.3569 | 0.3486 | ADIDA | 0.3569 |

Exponential smoothing, alone or with SBA, ties the model a week ahead on fresh food at every level above store x subcategory. Each time, the 95% moving block bootstrap interval of the difference crosses zero. The model is ahead from store x subcategory down, by about 5% at product (all stores) and product x city. Against the baseline a calibration week would have picked, the hindsight pick is 114.5% better at the total, 35.3% at the city and 15.4% at the store, so the ties are a conservative reading.

The When Reconciliation Helps notebook refits both models on the history up to June 25, 2024 and forecasts the last scored week, June 26 to July 2. Before reconciliation the six stores summed to 2,700 units, the total model said 2,657 and the products summed to 2,689, against an actual 2,690. The refit differs from the stored run by up to 0.0065 in WAPE (median 0.0014) because of library releases.

| Method | WRMSSE on the calibration week | WRMSSE, mean of the three scored weeks |
|---|---:|---:|
| Model, unreconciled | 0.892 | 0.740 |
| Bottom up | 0.905 | 0.730 |
| OLS | 0.904 | 0.752 |
| WLS, structural weights | 0.883 | 0.713 |
| WLS, residual variance weights | 0.874 | 0.712 |
| **MinT with shrinkage (shipped)** | **0.868** | 0.714 |

Making the numbers add up costs little below the total. In the refit week the weighted methods improved every level from the city to store x subcategory by 4.2% to 15.4%, while every method made the total worse, by 3.8% to 34.1%. MinT got the week's total exactly right at 2,690 and still added up to 95 units of absolute daily error at the total against 87 for the total model, because it traded the total model's daily shape for the products' weekly level. Over the three stored weeks MinT beat the unreconciled model in 33 of 36 pairs of level and week, and the total lost in two weeks and gained in one, 6.2% worse on average. Reconciled ETS + SBA beat the shipped forecast at six levels in the refit week, so coherence alone is no reason to prefer the model.

The Forecasting the Example Items notebook fits both models on all 97 days and forecasts July 3 to 9, 2024, with four example products defined inline with a planned discount and promotion. The forecast adds up to within 3.4e-13 every day, and next week's total is 2,562 units under the plan, 4.8% below the last week of the data.

| Example | Plan for next week | Sold last week | Forecast, last plan carried forward | Forecast, planned |
|---|---|---:|---:|---:|
| `product_117_store_531` | markdown to 0.7 with a promotion | 25.5 | 20.3 | 33.6 |
| `product_70_store_531` | promotion ends | 50.1 | 56.5 | 43.4 |
| `product_580_store_293` | unchanged | 30.0 | 29.0 | 29.0 |
| `product_129_store_533` | unchanged, shelf empty 96 of 112 hours | 0.7 | 0.8 | 0.8 |

The markdown raises the forecast by 65.3% and the end of the promotion lowers it by 23.1%. Both sizes come from history in which discounts and sales may share a cause, so neither measures the effect of setting a discount.

### M5 benchmark (metrics only)

The M5 figures come from the M5 Accuracy notebook, where the shipped forecast on M5 is WLS with residual variance weights, picked on the calibration fold. Each state holds one store in this slice, so the store, store x category, store x department and item x store levels repeat earlier levels, and the table shows the eight distinct ones.

| Level | Strongest baseline | Baseline WAPE | Model WAPE | 95% interval of the difference | Folds won | Verdict |
|---|---|---:|---:|---|---|---|
| Total | same weekday mean | 0.0644 | 0.0591 | `-0.0129` to 0.0023 | 2/3 | tie |
| State | ETS | 0.1102 | **0.0978** | `-0.0179` to `-0.0074` | 3/3 | model |
| Category | ETS | 0.0928 | **0.0826** | `-0.0196` to `-0.0004` | 3/3 | model |
| Department | same weekday mean | 0.1258 | 0.1217 | `-0.0109` to 0.0019 | 2/3 | tie |
| State x category | ETS | 0.1466 | **0.1341** | `-0.0170` to `-0.0076` | 3/3 | model |
| State x department | same weekday mean | 0.2041 | **0.1904** | `-0.0184` to `-0.0081` | 3/3 | model |
| Item | 28 day moving average | 0.4998 | **0.4712** | `-0.0353` to `-0.0223` | 3/3 | model |
| Item x state | 28 day moving average | 0.7427 | **0.7292** | `-0.0186` to `-0.0086` | 3/3 | model |

| Method | WRMSSE, mean of the three scored folds | Calibration fold |
|---|---:|---:|
| Seasonal naive | 0.865 | 0.858 |
| Same weekday mean | 0.680 | 0.700 |
| ETS + SBA | 0.676 | **0.628** |
| Model, unreconciled | 0.632 | 0.716 |
| **WLS with variance weights (shipped)** | **0.627** | 0.703 |

With two years of history and a 28 day horizon the model wins at 6 of the 8 distinct levels and ties at the total and the department, whereas on FreshRetailNet's 97 days it ties at every level above store x subcategory. The wins at the state, its crossings and the items hold in every fold, while 94% of the total's gain and 80% of the category's come from the last fold. ETS + SBA won the calibration fold by 0.075, more than the model led any scored fold. For the weekly store x department order, on a store x department that sells 256 units a week, the shipped forecast misses by 24.0 units against 24.8 for the same weekday mean, and it is 14.3% worse than that rule on FOODS_1.

In the M5 Uncertainty notebook the 95% range holds at every level (95.2% to 96.4% of days), which makes it fit for sizing safety stock. The 80% range is too wide at the category (89.3%) and the department (84.2%). Because the ranges have the same width in units every day, it covers only 74.1% of weekend days against 86.6% of weekdays. The weighted scaled pinball loss is 0.164 against 0.175 for ranges around the same weekday mean. On FreshRetailNet the 80% range at product x store is two to four points short in every store.

The Intermittent Items notebook finds 90% of M5's item and store series intermittent or lumpy, against 3% of the FreshRetailNet sample. On M5's intermittent series every method lands between 0.940 and 0.978 WAPE. The shipped forecast is level there with TSB, ADIDA and the moving average, and the count model takes 339 times as long as ADIDA per fold. On fresh food the model beats ADIDA, the best simple method, on erratic series (0.510 against 0.671) and intermittent series (0.491 against 0.530). In the slow classes, 78% to 84% of the zero sale days had the shelf empty all day.

## The notebooks

Read the notebooks in this order. Each one reads its files from `data/` and rebuilds every feature, model and table it needs, so any notebook also runs on its own. Run times are from a run on a laptop and vary with the load on the machine.

| Notebook | Question it answers | Run time |
|---|---|---|
| [Exploratory Data Analysis](notebooks/Retail_Demand_Forecasting_Exploratory_Data_Analysis_%28EDA%29.ipynb) | How noisy is each level of the hierarchy, how strong is the week, how hard are the simple rules to beat, and what do empty shelves and discounts do to sales? | about 10 seconds |
| [When Reconciliation Helps](notebooks/Retail_Demand_Forecasting_When_Reconciliation_Helps.ipynb) | How far apart are forecasts made at each level, which levels gain and which pay when reconciliation makes the levels add up, and does a reconciled simple rule do as well? | about 30 seconds, most of it the two model fits and exponential smoothing |
| [Forecasting the Example Items](notebooks/Retail_Demand_Forecasting_Forecasting_the_Example_Items.ipynb) | What does the model forecast next week for four example products under a planned markdown, the end of a promotion and no change, and does the whole forecast add up and look plausible? | about 30 seconds |
| [M5 Accuracy](notebooks/Retail_Demand_Forecasting_M5_Accuracy.ipynb) | At which distinct levels does the model beat the strongest baseline on M5 by more than the noise, how steady are the wins over the folds, and why do the wins not carry over to fresh food? | under a minute |
| [M5 Uncertainty](notebooks/Retail_Demand_Forecasting_M5_Uncertainty.ipynb) | Do the 80% and 95% ranges hold at every level, over the 28 days and on every weekday, and do the ranges beat those around the simple rule? | about 10 seconds |
| [Intermittent Items](notebooks/Retail_Demand_Forecasting_Intermittent_Items.ipynb) | Which series sell on few days, does the model beat Croston, SBA, TSB and ADIDA on those series, and is the model worth its cost there? | about 10 seconds |

## Quickstart

```bash
make setup       # uv sync --locked into .venv
make notebooks   # rerun all notebooks in place and keep the outputs
make check       # ruff, then execute every notebook without saving
```

The FreshRetailNet sample and both stored results are committed, so nothing needs the network after `make setup`. jupyterlab is not a dependency of the project. If it is installed in `.venv`, `uv run jupyter lab` opens the notebooks, and on a fresh setup `uv run --with jupyterlab jupyter lab` adds it for that session only. `make help` lists every target.

## Project structure

```text
Retail-Demand-Forecasting/
├── data/
│   ├── backtest_freshretailnet.json    stored results of the FreshRetailNet backtest
│   ├── backtest_m5.json                stored metrics of the M5 backtest, no sales
│   └── freshretailnet_sample.csv.gz    six stores of FreshRetailNet-50K, 30,846 rows
├── notebooks/
│   ├── Retail_Demand_Forecasting_Exploratory_Data_Analysis_(EDA).ipynb
│   ├── Retail_Demand_Forecasting_When_Reconciliation_Helps.ipynb
│   ├── Retail_Demand_Forecasting_Forecasting_the_Example_Items.ipynb
│   ├── Retail_Demand_Forecasting_M5_Accuracy.ipynb
│   ├── Retail_Demand_Forecasting_M5_Uncertainty.ipynb
│   └── Retail_Demand_Forecasting_Intermittent_Items.ipynb
├── .gitattributes
├── .gitignore
├── .pre-commit-config.yaml
├── DATA_SOURCES.md
├── Makefile
├── README.md
├── pyproject.toml
└── uv.lock
```

## Tech stack

| Part | Choice |
|---|---|
| Language | Python 3.12 and 3.13 |
| Environment | uv with `uv.lock`, `package = false` |
| Data | pandas, NumPy |
| Models | scikit-learn (histogram gradient boosting with a Poisson loss), statsmodels (exponential smoothing), Croston, SBA, TSB and ADIDA written out in the notebooks |
| Reconciliation and metrics | NumPy (bottom up, OLS, WLS, MinT with shrinkage, WAPE, WRMSSE), SciPy (binomial tests of coverage) |
| Plots | seaborn on matplotlib |
| Notebook execution | Jupyter through nbclient and ipykernel |
| Lint and format | ruff, pre-commit |

## Limitations and next steps

Every FreshRetailNet result covers six stores of one Chinese retailer over 97 days in spring and early summer 2024, with no yearly season, three scored weeks and one calibration week. Three weeks give rough bootstrap intervals, and a coin flip gives three wins out of three one time in eight. Picking the baseline in each headline row in hindsight favors the baseline, and one calibration week is too little to pick a baseline on. The reconciliation refit covers one week and differs slightly from the stored run because of library releases.

On days with an empty shelf, sales record only what was on the shelf, which can fall short of what shoppers wanted, and 78.7% of zero sale days had the shelf empty all day. Where stockouts repeat, every forecast here therefore understates demand. The discount and promotion effects the model uses are associations, and the markdown effect in the example notebook is not the effect of setting a discount. The forecast of the week after the data has no ranges and no actual sales to be scored against.

M5 runs only from stored metrics of three scored folds and one calibration fold in early 2016, on three stores, so no single day's error can be inspected and no M5 number can be recomputed here. The coverage intervals treat correlated days as independent and are narrower than the truth. The long rolling window is the most likely reason the model wins above the product level on M5 and not on fresh food, but the horizons, the products and the winning baselines also differ.

Estimating the demand lost to empty shelves from the hourly stock status would turn sales forecasts into demand forecasts. A longer FreshRetailNet history, or several calibration weeks, would allow the baseline and the reconciliation method to be picked without hindsight. Rerunning M5 with a 7 day horizon and the FreshRetailNet windows would test the history explanation, and ranges that vary by weekday would fix the weekend shortfall of the 80% range.
