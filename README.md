**English**　/　[Русский](README.ru.md)　　 [Full demo · 2:17](https://github.com/mihnin/BaseModel/releases/download/demo-v1/BaseModel-EN.mp4)　·　[Brief · 1:29](https://github.com/mihnin/BaseModel/releases/download/demo-v1/BaseModel-Brief-EN.mp4)　·　[Captions and downloads](https://github.com/mihnin/BaseModel/releases/tag/demo-v1)

# BaseModel | Forecasting for finance and operations

**How much cash will be tied up in inventory and receivables at month-end?** I built BaseModel to forecast working capital, EBITDA and other business metrics. This case study presents a management scenario 15 days before close and a separate one-month backtest on synthetic data.

[![BaseModel. Net working capital in millions of rubles, January to December 2025. Actuals, ensemble forecasts and the previous month. Open the English demo.](assets/cover-en.png)](https://github.com/mihnin/BaseModel/releases/download/demo-v1/BaseModel-EN.mp4)

I built BaseModel to compare forecasts with the decisions they support. An analyst can follow a figure from an Excel workbook to its model weights, compare it with actuals and record an adjustment before sending the plan for review.

**Public case study by [Aleksei Mikhnin](https://www.linkedin.com/in/aleksei-mikhnin-49143825/).** The monthly backtest uses synthetic data. The application source and business data remain private.

[15 days before close](#15-days-before-close)　·　[Results](#results)　·　[Where it fits](#where-it-fits)　·　[Architecture](#architecture)　·　[Interface gallery](GALLERY.md)

## 15 days before close

**What can still change this month?** I propose forecasting net working capital (NWC) and EBITDA at month-end with 15 days to act. The target is to come **within ±5% of actuals for each metric**. Testing that target requires a separate evaluation from the monthly backtest below.

[![BaseModel. A hypothetical working capital increase and EBITDA shortfall, with actions for treasury, operations and internal audit before close.](assets/impact-en.png)](assets/impact-en.pdf)

**Over 1,200 development hours saved**, by my estimate. Reusing the platform gave me a common process for loading data, training models, testing forecasts and reporting results. Each additional metric still needs its own business rules and validation.

**Over $300 million in potential business value** is my estimate of the opportunity across management initiatives. The time period is unspecified. Realized savings have yet to be substantiated in this public case. I assess cash released from working capital, financing costs and changes in EBITDA separately.

[Decisions and how to measure their impact](IMPACT.md)　·　[Download the slide](assets/impact-en.pdf)

## Results

**60 one-month forecasts** across five indicators. The most predictable series in this example was production volume. EBITDA had the largest relative error, even after the ensemble improved on the baseline.

| Indicator | Ensemble WAPE | Repeat last month | Planning question |
| :--- | ---: | ---: | :--- |
| Net working capital | **6.56%** | 8.17% | How much operating cash should treasury allow for? |
| Inventory | **3.66%** | 5.16% | How much capital could be held in stock? |
| EBITDA | **20.30%** | 25.28% | Which revenue and cost assumptions deserve a second look? |
| Logistics and freight | **7.16%** | 8.37% | Does the freight budget cover the expected workload? |
| Production volume | **2.03%** | 4.25% | Can the production schedule meet the plan? |

**How to read the numbers.** WAPE divides the sum of absolute forecast errors by the sum of absolute actuals for one indicator. Lower is better. Each row covers the same 12 months. These are synthetic backtest results. A business pilot needs its own error thresholds, costs of underestimating and overestimating, and comparison with the existing plan.

### One forecast, traced back to its inputs

For January 2025, the previous month’s working capital was **RUB 567.24 million**. The ensemble predicted **546.87 million**. The actual was **524.28 million**. The estimate was high by **22.59 million**, compared with **42.96 million** for the baseline. Even a better forecast can leave a material difference for treasury to investigate.

![January working capital forecast with weights for Chronos-2 Small, AutoETS and Naive](assets/weights-en.png)

### How the test worked

1. The synthetic workbook contains 12 monthly series from January 2020 through December 2025. In this example, net working capital equals inventory plus trade receivables less trade payables. Monetary values use millions of rubles. Production uses units.
2. I selected five series and ran the BASE calculation for January through December 2025. For each target month the training window ended at the preceding month. January used 60 months of history. December used 71. Each step predicted one month ahead.
3. Seven candidates ranged from Naive, SeasonalNaive and Average through AutoETS, AutoARIMA and Theta to the Chronos-2 Small transformer. The time-series ensemble used mean absolute error on earlier validation periods to assign weights. The application labels this result **TS_ML**.
4. Multiple models contributed to **51 of 60** forecasts. Nine used a single model. Chronos-2 received a positive weight in 32 forecasts. The mix changed with the indicator and the month.
5. I checked actuals and the previous-month baseline against the input workbook, then recalculated WAPE from the exported rows. The figures above use unadjusted forecasts. A separate sheet records model weights by month.

The batch ran through the application API. The recordings show configuration, the completed results and the Excel export. The time estimate on the setup screen is an interface estimate. The videos skip the wait for training.

[![Actuals, ensemble and baseline on the live application chart](assets/chart-en.png)](GALLERY.md)

## Where it fits

| Business area | Example outputs | Scope |
| :--- | :--- | :--- |
| Treasury and working capital | Net working capital, trade balances, inventory | The demo forecasts working capital and inventory directly. Component forecasts can be configured separately. |
| Financial reporting | Revenue, cost of sales, gross profit, operating expenses, EBITDA | EBITDA was tested. Further statement lines need their own definitions and validation. |
| Manufacturing and supply chain | Production, shipments, freight costs, stock levels | Production and freight were tested. Keep physical units separate from monetary amounts. |
| Tax planning | Tax payments by company and tax category, comparisons with actuals | A separate workflow in the product. Outside this backtest. |
| Management review | Forecast, actual, absolute and relative error, manual adjustment, final plan | The demo exports the original forecast with zero adjustments. |

**Planning options.** BASE uses the series history. BASE+ can incorporate additional drivers where the required data is available at forecast time. Per-indicator analysis helps distinguish the best historical score from the model actually in use. Optional language-model explanations can help analysts review deviations. The recorded calculation used the forecasting models alone.

## Architecture

![The six stages from input and validation to forecasting, persistence and review](assets/architecture-en.png)

| Component | Responsibility |
| :--- | :--- |
| Next.js interface | Choose indicators and periods, inspect charts, compare models and export results in English or Russian. |
| FastAPI | Receive workbooks, check the input, create jobs and expose results to the interface. |
| Redis and Celery | Queue long-running batches, run them in the background and report progress. |
| AutoGluon | Train candidates, assess historical performance and combine forecasts per series and month. The demo used local CPU inference. |
| PostgreSQL and Excel | Preserve results for review. Export actuals, forecasts, corrections and ensemble composition. |
| Enterprise deployment | Keycloak can provide sign-in and roles. Integration with a company’s identity provider and data sources is a separate deployment step. |

### Where I would take it next

For financial statements, I would connect the relevant ledger and management reporting lines, then reconcile the income statement, balance sheet and cash flow forecast. For supply planning, I would test how changes in shipment volume or lead time affect inventory and cash. A pilot could start with a monthly SAP extract and compare the model with the existing planning process over several closes.

**What decision would change if your forecast were more reliable?** [Contact me on LinkedIn](https://www.linkedin.com/in/aleksei-mikhnin-49143825/) with the indicator, horizon and cost of a miss. A description is enough for a first conversation.

[Aleksei Mikhnin](https://github.com/mihnin)　·　[Interface gallery](GALLERY.md)　·　[Video and captions](https://github.com/mihnin/BaseModel/releases/tag/demo-v1)

