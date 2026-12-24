# Retail Sales Forecasting and Inventory Planning with KNIME

A retail analytics project that uses **KNIME Analytics Platform** and **Linear Regression** to explore weekly store-level sales data and evaluate predictions for selected sales, revenue, and pricing variables. The dataset also contains inventory, promotion, holiday, supplier, and demand-risk information that can support further inventory-planning analysis.

## Project Overview

This project uses a dataset of **50,000 records and 20 columns**, covering **25 stores**, **20 products**, five regions, and five product categories. The recorded weekly dates run from **1 January 2024 to 24 November 2025**.

The current KNIME workflow applies data preparation and then runs separate regression branches for five numerical targets:

- `Sales_Units`
- `Revenue_INR`
- `Unit_Price_INR`
- `Competitor_Price_INR`
- `Previous_Week_Sales`

The purpose of the project is to demonstrate a repeatable data-preparation and regression-evaluation workflow. The reported scores should be interpreted as the results of the current KNIME configuration, not as proof that the models are production-ready forecasting systems.

## Dataset

**File:** `sales_forecasting_inventory_planning_50k(2).csv`  
**Records:** 50,000  
**Features:** 20  
**Time coverage:** 2024-01-01 to 2025-11-24  
**Frequency:** 100 distinct weekly date values

### Dataset dimensions

| Attribute | Description |
|---|---|
| Stores | 25 store IDs |
| Products | 20 product IDs |
| Regions | North, South, East, West, Central |
| Product categories | Beverages, Dairy, Household, Personal Care, Snacks |
| Currency | Indian rupees (INR), as indicated by the column names |
| Temperature | Degrees Celsius, as indicated by the column name |

### Column reference

| Column | Description |
|---|---|
| `Record_ID` | Unique record identifier |
| `Week_Start` | Start date of the weekly record |
| `Store_ID` | Store identifier |
| `Region` | Geographic region of the store |
| `Product_ID` | Product identifier |
| `Product_Category` | Product category |
| `Unit_Price_INR` | Unit selling price in INR |
| `Discount_Pct` | Discount percentage |
| `Promotion_Flag` | Indicates whether a promotion was active (`Yes`/`No`) |
| `Marketing_Spend_INR` | Marketing expenditure in INR |
| `Competitor_Price_INR` | Competitor price in INR |
| `Temperature_C` | Temperature in degrees Celsius |
| `Holiday_Flag` | Indicates whether the record is associated with a holiday (`Yes`/`No`) |
| `Previous_Week_Sales` | Sales units recorded for the previous week |
| `Inventory_On_Hand` | Available inventory quantity |
| `Supplier_Lead_Time_Days` | Supplier lead time in days |
| `Sales_Units` | Units sold during the week |
| `Revenue_INR` | Revenue in INR |
| `Stockout_Risk` | Stockout-risk category (`High`/`Low`) |
| `Demand_Level` | Demand category (`High`/`Medium`/`Low`) |

## KNIME Workflow

The workflow shown in KNIME follows this structure:

```mermaid
flowchart LR
    A[CSV Reader] --> B[Missing Value]
    B --> C[Column Filter]
    C --> D1[Table Partitioner]
    C --> D2[Table Partitioner]
    C --> D3[Table Partitioner]
    C --> D4[Table Partitioner]
    C --> D5[Table Partitioner]

    D1 --> E1[Linear Regression Learner]
    E1 --> F1[Regression Predictor]
    D1 --> F1
    F1 --> G1[Numeric Scorer: Revenue]

    D2 --> E2[Linear Regression Learner]
    E2 --> F2[Regression Predictor]
    D2 --> F2
    F2 --> G2[Numeric Scorer: Sales Units]

    D3 --> E3[Linear Regression Learner]
    E3 --> F3[Regression Predictor]
    D3 --> F3
    F3 --> G3[Numeric Scorer: Competitor Price]

    D4 --> E4[Linear Regression Learner]
    E4 --> F4[Regression Predictor]
    D4 --> F4
    F4 --> G4[Numeric Scorer: Unit Price]

    D5 --> E5[Linear Regression Learner]
    E5 --> F5[Regression Predictor]
    D5 --> F5
    F5 --> G5[Numeric Scorer: Previous Week Sales]
```

### Workflow stages

1. **CSV Reader** – imports the retail dataset.
2. **Missing Value** – handles missing entries before model training. The replacement rules should be documented in the saved KNIME workflow.
3. **Column Filter** – selects the fields used in each regression task and removes fields that should not be model inputs.
4. **Table Partitioner** – separates data for model training and evaluation.
5. **Linear Regression Learner** – fits a separate linear regression model for each selected target.
6. **Regression Predictor** – generates predictions for the evaluation data.
7. **Numeric Scorer** – compares predicted values with the reference column and reports regression metrics.

The screenshots establish the node sequence and target columns, but do not show the partition ratio, sampling method, random seed, missing-value replacement rules, or the final predictor list. Record these settings in the KNIME workflow or project documentation to make the evaluation fully reproducible.

## Model Evaluation Results

The following values are transcribed from the KNIME **Numeric Scorer** outputs shown for the five regression branches.

| Prediction target | R² | MAE | RMSE | MAPE |
|---|---:|---:|---:|---:|
| `Sales_Units` | 0.856 | 16.086 units | 23.778 units | 16.3% |
| `Unit_Price_INR` | 0.856 | ₹29.977 | ₹46.790 | 37.1% |
| `Revenue_INR` | 0.843 | ₹2,795.013 | ₹4,169.825 | 41.2% |
| `Competitor_Price_INR` | 0.830 | ₹33.014 | ₹51.136 | 38.3% |
| `Previous_Week_Sales` | 0.779 | 20.242 units | 28.696 units | 20.6% |

**Metric notes**

- **R²** measures the proportion of variance explained by the regression model; it is not a percentage of predictions that are correct.
- **MAE** is the mean absolute difference between predicted and observed values, expressed in the target's units.
- **RMSE** penalizes larger errors more strongly than MAE and is expressed in the target's units.
- **MAPE** is shown as a percentage. The KNIME outputs displayed decimal values (for example, `0.163`), converted here to percentages (16.3%).

The current results show the highest displayed R² for `Sales_Units` and `Unit_Price_INR` (0.856). However, the percentage errors for the price and revenue targets remain substantial. Model choice should therefore consider the error scale and the practical use of each prediction, not R² alone.

> **Adjusted R² configuration note:** The Numeric Scorer configuration visible in the screenshots has **Number of predictors = 0**. The displayed adjusted R² is therefore not a properly parameter-count-adjusted comparison of the fitted models. Set this field to the actual number of predictors used by each model before reporting adjusted R².

## Data Quality

The CSV contains missing values in several descriptive and predictor columns. The target columns `Sales_Units` and `Revenue_INR` have no missing values in the supplied file.

| Column | Missing records | Missing (%) |
|---|---:|---:|
| `Competitor_Price_INR` | 1,731 | 3.462% |
| `Marketing_Spend_INR` | 1,494 | 2.988% |
| `Temperature_C` | 1,260 | 2.520% |
| `Previous_Week_Sales` | 960 | 1.920% |
| `Discount_Pct` | 963 | 1.926% |
| `Inventory_On_Hand` | 903 | 1.806% |
| `Unit_Price_INR` | 803 | 1.606% |
| `Supplier_Lead_Time_Days` | 596 | 1.192% |
| `Region` | 293 | 0.586% |
| `Product_Category` | 192 | 0.384% |

No missing values were found in `Record_ID`, `Week_Start`, `Store_ID`, `Product_ID`, `Promotion_Flag`, `Holiday_Flag`, `Sales_Units`, `Revenue_INR`, `Stockout_Risk`, or `Demand_Level`.

## How to Run the Project

### Requirements

- [KNIME Analytics Platform](https://www.knime.com/downloads)
- The CSV dataset included in this repository or provided separately

### Steps

1. Clone or download this repository.
2. Place the CSV file in the project's `data/` directory, or update the file path in the KNIME **CSV Reader** node.
3. Open the KNIME workflow represented by the pipeline above, or recreate it using the listed nodes.
4. Configure the **Missing Value** node and document the replacement strategy for each affected column.
5. Configure **Column Filter** and each **Linear Regression Learner** with the intended target and predictor columns.
6. Configure each **Table Partitioner**. For a genuine future-sales forecasting test, use a chronological split: train on earlier weeks and evaluate on later weeks.
7. Execute the workflow and inspect the **Numeric Scorer** output for each target.
8. Save the KNIME workflow so that the node settings and results can be reproduced.

## Interpretation and Limitations

- The workflow currently demonstrates separate linear regression tasks. It does not, by itself, establish a complete inventory optimization system or a production forecasting service.
- Because the data are weekly, a random row split can place records from later weeks in the training set while earlier weeks are in the test set. A chronological holdout is more appropriate when the intended use is forecasting future weeks.
- Exclude `Record_ID` from model inputs. It is an identifier rather than a meaningful business predictor.
- Review the predictor list separately for every target to prevent target leakage. In particular, `Revenue_INR` closely follows the calculation `Sales_Units × Unit_Price_INR × (1 − Discount_Pct / 100)` for most complete rows, subject to rounding and some exceptions. Those fields should not be used as predictors for an independent revenue forecast unless they would genuinely be known at prediction time.
- The `Region` and `Product_Category` fields contain missing values. Categorical predictors must be handled consistently and encoded appropriately if included in a regression model.
- MAPE can be difficult to interpret when actual values are near zero. Consider reporting MAE and RMSE alongside MAPE.
- The source CSV does not state its provenance or a redistribution license. Confirm the data's origin and usage rights before publishing it publicly.

## Future Improvements

- Evaluate models using a chronological train/validation/test split.
- Establish a simple baseline, such as the previous week's sales, for comparison.
- Compare Linear Regression with tree-based regression methods such as Random Forest and Gradient-Boosted Trees.
- Tune and document target-specific feature sets and missing-value handling.
- Develop separate classification workflows for `Stockout_Risk` and `Demand_Level`.
- Add forecast visualizations and inventory-replenishment recommendations after validating model performance.

## Suggested Repository Structure

```text
.
├── data/
│   └── sales_forecasting_inventory_planning_50k(2).csv
├── workflow/
│   └── retail_sales_forecasting.knwf
├── images/
│   └── knime-workflow.png
├── README.md
└── LICENSE
```

This is a suggested structure. Add the KNIME workflow, screenshots, and license file only when those files are available and ready to publish.

## Tools and Technologies

- **KNIME Analytics Platform** – workflow development and execution
- **Linear Regression** – numerical prediction
- **KNIME Numeric Scorer** – regression evaluation
- **CSV** – source data format

## License and Data Attribution

No license or data-provenance statement was included with the supplied CSV. Add the appropriate project license and dataset attribution before making the repository public. Do not assume that the dataset may be redistributed simply because it is available as a CSV file.

---

*Maintained by: [Your Name]*
