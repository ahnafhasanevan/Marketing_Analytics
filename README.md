# Marketing Analytics Laboratory Portfolio

This repository contains the laboratory assignments for **DS 4115 Marketing Analytics**. It presents an end-to-end marketing analytics workflow covering exploratory analysis, customer segmentation, market basket analysis, churn modeling, lifetime value forecasting, experimentation, and causal inference.

The projects combine Python-based analysis, statistical methods, machine learning, Power BI/Tableau reporting, interactive dashboards, and written reports.

## Laboratory Overview

| Lab | Topic | Primary Work |
|---|---|---|
| Lab 1 | Marketing Analytics Report | Foundational marketing analytics report and course deliverable. |
| Lab 2 | Digital Conversion Funnel EDA | Constructed and analyzed a digital conversion funnel from synthetic session data. |
| Lab 3 | RFM Segmentation and Tableau | Segmented customers using RFM metrics and K-Means, then reported the results. |
| Lab 4 | Market Basket and Cross-Sell | Applied Apriori and FP-Growth validation to identify frequently co-purchased products. |
| Lab 5 | Subscription Churn Prediction | Built and compared churn models, addressed class imbalance, and explained predictions with SHAP. |
| Lab 6 | Customer Lifetime Value and Demand | Estimated customer lifetime value and forecasted seasonal revenue with BG/NBD, Gamma-Gamma, and Prophet. |
| Lab 7 | A/B Testing and Hypothesis Testing | Evaluated a simulated website experiment using power analysis, conversion tests, revenue tests, and confidence intervals. |
| Lab 8 | Causal Inference | Estimated campaign impact using propensity score matching and difference-in-differences. |

## Lab 1: Marketing Analytics Report

[`Lab 1 Report.pdf`](Lab%201%20Report.pdf) presents the course's first laboratory report and establishes the foundational analysis and reporting format used throughout the portfolio.

**Deliverable:** Final PDF report

## Lab 2: Digital Conversion Funnel EDA

[`Lab2_improvised_Funnel_EDA.ipynb`](Lab2_improvised_Funnel_EDA.ipynb) analyzes a simulated GA4-style digital funnel.

- Generated 20,000 reproducible synthetic sessions.
- Tracked progression through session start, add-to-cart, and purchase stages.
- Calculated stage conversion rates and step-to-step drop-off.
- Audited missing values and applied median imputation.
- Compared behavior by device category and engagement level.
- Examined correlations and validated the cleaned dataset.

**Deliverable:** Jupyter notebook

**Key libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`

## Lab 3: RFM Segmentation and Tableau Reporting

[`Lab3_RFM_KMeans_Tableau_Report.pdf`](Lab3_RFM_KMeans_Tableau_Report.pdf) presents the Lab 3 RFM customer segmentation analysis.

- Calculated recency, frequency, and monetary-value customer metrics.
- Applied K-Means clustering to identify distinct customer segments.
- Prepared Tableau-compatible outputs and interpreted segment behavior.
- Connected customer segments to practical marketing and retention actions.

**Deliverable:** Final PDF report

## Lab 4: Market Basket and Cross-Sell Analysis

[`Lab4_Market_Basket_Apriori.ipynb`](Lab4_Market_Basket_Apriori.ipynb) implements a retail cross-sell intelligence pipeline.

- Generated 8,000 synthetic transactions across 28 products.
- Encoded baskets as a binary sparse matrix.
- Discovered frequent itemsets with Apriori.
- Evaluated association rules using support, confidence, lift, and redundancy measures.
- Cross-checked results against FP-Growth and threshold sensitivity.
- Exported findings for dashboard reporting and cross-sell recommendations.

Supporting deliverables:

- [`Lab4_Market_Basket_PowerBI.pbix`](Lab4_Market_Basket_PowerBI.pbix) - interactive Power BI report.
- [`Lab4_Market Basket Cross-Sell Dashboard.html`](Lab4_Market%20Basket%20Cross-Sell%20Dashboard.html) - standalone HTML dashboard containing lift affinity and a product co-purchase network.
- [`Lab4_Market_Basket_Report_Final.pdf`](Lab4_Market_Basket_Report_Final.pdf) - complete written findings.

**Key libraries:** `pandas`, `numpy`, `matplotlib`, `scipy`, `networkx`, `mlxtend`

## Lab 5: Subscription Churn Prediction

[`Lab5_Subscription_Churn_SHAP.ipynb`](Lab5_Subscription_Churn_SHAP.ipynb) develops and interprets a subscription churn prediction workflow.

- Prepared and explored a synthetic subscription customer dataset.
- Encoded categorical features and evaluated multiple model configurations.
- Applied SMOTE to address class imbalance in training.
- Compared logistic regression and gradient boosting performance.
- Used ROC-AUC and classification metrics to assess predictive quality.
- Applied SHAP values to explain the variables that influence churn predictions.

[`Lab5_Churn_Prediction_Report.pdf`](Lab5_Churn_Prediction_Report.pdf) summarizes the analysis and business implications.

**Key libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `shap`

## Lab 6: Customer Lifetime Value and Revenue Forecasting

[`Lab6_CLV_Prophet_Forecasting.ipynb`](Lab6_CLV_Prophet_Forecasting.ipynb) combines customer-level value estimation with demand forecasting.

- Generated synthetic transaction data.
- Built a weekly purchase summary for probability-based purchasing models.
- Used BG/NBD to estimate repeat-purchase behavior.
- Used a Gamma-Gamma model to estimate expected transaction value.
- Produced discounted 12-month customer lifetime value estimates.
- Fit Prophet to forecast 90 days of daily revenue with seasonal patterns and prediction intervals.
- Exported customer CLV and forecast tables for Power BI.

Supporting deliverables:

- [`Lab6_CLV_Prophet_PowerBI.pbix`](Lab6_CLV_Prophet_PowerBI.pbix) - Power BI dashboard.
- [`Lab6_CLV_Prophet_Report.pdf`](Lab6_CLV_Prophet_Report.pdf) - final report.

**Key libraries:** `pandas`, `numpy`, `lifetimes`, `prophet`

## Lab 7: A/B Testing and Statistical Validation

[`Lab7_AB_Testing_Power_Stats.ipynb`](Lab7_AB_Testing_Power_Stats.ipynb) evaluates a simulated website redesign experiment.

- Generated control and treatment-group data.
- Conducted sample-size and statistical-power analysis.
- Applied a chi-square test to compare conversion outcomes.
- Calculated confidence intervals for conversion rates.
- Used Welch's two-sample t-test to compare revenue.
- Calculated confidence intervals for the difference in revenue.
- Reached a stakeholder-facing experiment decision.

[`Lab7_AB_Verification.ipynb`](Lab7_AB_Verification.ipynb) provides an independent verification workflow for the power analysis and hypothesis-test calculations. [`Lab7_AB_Testing_Report.pdf`](Lab7_AB_Testing_Report.pdf) presents the complete findings.

**Key libraries:** `pandas`, `numpy`, `scipy`, `statsmodels`

## Lab 8: Causal Inference with PSM and Difference-in-Differences

[`Lab_8_Causal-Inference.ipynb`](Lab_8_Causal-Inference.ipynb) estimates the causal impact of a customer campaign when treatment is not randomly assigned.

- Generated 2,400 customers with region, pre-period spend, prior visits, loyalty tenure, and campaign exposure.
- Estimated propensity scores with logistic regression.
- Performed 1:1 nearest-neighbor propensity score matching.
- Used standardized mean differences to assess covariate balance before and after matching.
- Estimated campaign effects with difference-in-differences using clustered standard errors.
- Compared naive DiD results with PSM-adjusted DiD.
- Examined causal lift across regions and included a dashboard preview.

In the saved notebook, matching produced 309 treated-control pairs. The standardized mean difference for propensity score decreased from approximately 0.9993 to 0.0002, and the PSM-adjusted DiD estimate was approximately **14.61 in spend**, with a **95% confidence interval of 12.91 to 16.30**.

Supporting deliverables:

- [`Lab8_Causal_Inference_Report.pdf`](Lab8_Causal_Inference_Report.pdf) - final written report.
- [`Lab_8_Causal-Inference.pbit`](Lab_8_Causal-Inference.pbit) - Power BI template for dashboard reconstruction.

**Key libraries:** `pandas`, `numpy`, `scikit-learn`, `statsmodels`, `matplotlib`

## Repository Structure

```text
Marketing_Analytics/
├── Lab 1 Report.pdf
├── Lab2_improvised_Funnel_EDA.ipynb
├── Lab3_RFM_KMeans_Tableau_Report.pdf
├── Lab4_Market_Basket_Apriori.ipynb
├── Lab4_Market Basket Cross-Sell Dashboard.html
├── Lab4_Market_Basket_PowerBI.pbix
├── Lab4_Market_Basket_Report_Final.pdf
├── Lab5_Subscription_Churn_SHAP.ipynb
├── Lab5_Churn_Prediction_Report.pdf
├── Lab6_CLV_Prophet_Forecasting.ipynb
├── Lab6_CLV_Prophet_PowerBI.pbix
├── Lab6_CLV_Prophet_Report.pdf
├── Lab7_AB_Testing_Power_Stats.ipynb
├── Lab7_AB_Verification.ipynb
├── Lab7_AB_Testing_Report.pdf
├── Lab_8_Causal-Inference.ipynb
├── Lab_8_Causal-Inference.pbit
├── Lab8_Causal_Inference_Report.pdf
└── README.md
```

## Viewing and Running the Projects

### Jupyter notebooks

Create a Python environment and install the shared dependencies:

```bash
pip install pandas numpy matplotlib seaborn scipy networkx mlxtend scikit-learn shap lifetimes prophet statsmodels
```

Open Jupyter:

```bash
jupyter notebook
```

Run each notebook from the top so that generated datasets, intermediate tables, model outputs, and visualizations are created in the intended order.

### Interactive dashboard

Open [`Lab4_Market Basket Cross-Sell Dashboard.html`](Lab4_Market%20Basket%20Cross-Sell%20Dashboard.html) directly in a browser. The file is self-contained and does not require a local server.

### Reports and BI files

- Open PDF reports with any PDF reader.
- Open the `.pbix` files in Microsoft Power BI Desktop.
- Open [`Lab_8_Causal-Inference.pbit`](Lab_8_Causal-Inference.pbit) in Microsoft Power BI Desktop to reconstruct the Lab 8 reporting template.
- The Lab 6 notebook generates the CSV inputs used by its Power BI project.

## Academic Context

This repository is maintained for academic and learning purposes. The analyses use synthetic or course-provided datasets unless stated otherwise, and results should be interpreted as demonstrations of marketing analytics methods.
