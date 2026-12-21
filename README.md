# Marketing Analytics Course Repository

This repository contains course assignments and supporting outputs for **DS 4115 Marketing Analytics**. It brings together digital funnel analysis, customer segmentation, market-basket analysis, subscription churn prediction, customer lifetime value forecasting, A/B testing, dashboards, and final reports created during the course.

## Course Work

### Lab 2 — Digital Conversion Funnel EDA

[`Lab2_improvised_Funnel_EDA.ipynb`](Lab2_improvised_Funnel_EDA.ipynb) uses synthetic GA4-style session logs to analyze a digital conversion funnel.

It includes:

- Generation of 20,000 reproducible synthetic sessions
- Funnel stages: session start → add to cart → purchase
- Conversion and step-to-step drop-off calculations
- Missing-value detection and median imputation
- Device-category and engagement analysis
- Correlation analysis and visualization
- Data-quality validation checks

**Key libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`

### Lab 3 — RFM Segmentation and Tableau Reporting

[`Lab3_RFM_KMeans_Tableau_Report.pdf`](Lab3_RFM_KMeans_Tableau_Report.pdf) is the final Lab 3 report covering RFM-based customer segmentation and K-Means clustering.

### Lab 4 — Market Basket and Cross-Sell Analysis

[`Lab4_Market_Basket_Apriori.ipynb`](Lab4_Market_Basket_Apriori.ipynb) builds an association-rule mining pipeline using Apriori and FP-Growth-style validation workflows.

It includes:

- Synthetic point-of-sale basket generation
- 8,000 baskets with 28 products
- Binary basket encoding and sparse-matrix comparison
- Frequent itemset discovery with Apriori
- Association-rule support, confidence, lift, and redundancy analysis
- Threshold sensitivity and algorithm cross-checks
- Cross-sell recommendations and export for reporting

**Key libraries:** `pandas`, `numpy`, `matplotlib`, `scipy`, `networkx`, `mlxtend`

Supporting Lab 4 deliverables:

- [`Lab4_Market Basket Cross-Sell Dashboard.html`](Lab4_Market%20Basket%20Cross-Sell%20Dashboard.html) — interactive HTML dashboard with lift affinity, association rules, and a category co-purchase network
- [`Lab4_Market_Basket_PowerBI.pbix`](Lab4_Market_Basket_PowerBI.pbix) — Power BI report
- [`Lab4_Market_Basket_Report_Final.pdf`](Lab4_Market_Basket_Report_Final.pdf) — final Lab 4 report

### Lab 5 — Subscription Churn Prediction with SHAP

[`Lab5_Subscription_Churn_SHAP.ipynb`](Lab5_Subscription_Churn_SHAP.ipynb) develops a machine-learning workflow for predicting subscription customer churn and interpreting model predictions.

The work covers:

- Subscription customer churn data preparation and exploratory analysis
- Feature engineering and preprocessing
- Training and evaluation of churn prediction models
- Model performance comparison
- Feature-importance analysis using SHAP values
- Interpretation of the factors that contribute to customer churn

**Key libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `shap`

[`Lab5_Churn_Prediction_Report.pdf`](Lab5_Churn_Prediction_Report.pdf) presents the complete Lab 5 findings and recommendations.

### Lab 6 — Customer Lifetime Value and Seasonal Demand Forecasting

[`Lab6_CLV_Prophet_Forecasting.ipynb`](Lab6_CLV_Prophet_Forecasting.ipynb) generates synthetic transaction data, estimates 12-month customer lifetime value with BG/NBD and Gamma-Gamma models, and forecasts 90 days of daily revenue with Prophet.

The notebook generates Power BI input files in `lab6_data`:

- `customer_clv_12m_forecast.csv` — customer-level CLV estimates and tiers
- `seasonal_demand_prophet_forecast.csv` — historical and forecast daily revenue with prediction intervals

[`Lab6_CLV_Prophet_PowerBI.pbix`](Lab6_CLV_Prophet_PowerBI.pbix) contains the Power BI report, and [`Lab6_CLV_Prophet_Report.pdf`](Lab6_CLV_Prophet_Report.pdf) presents the Lab 6 analysis and findings.

**Key libraries:** `pandas`, `numpy`, `lifetimes`, `prophet`

### Lab 7 — A/B Testing, Power Analysis, and Hypothesis Testing

[`Lab7_AB_Testing_Power_Stats.ipynb`](Lab7_AB_Testing_Power_Stats.ipynb) evaluates a simulated website redesign experiment comparing a control group with a treatment group.

The notebook covers:

- Synthetic A/B test dataset generation
- Sample-size and statistical-power analysis
- Chi-square testing for conversion outcomes
- Confidence intervals for conversion rates
- Welch's two-sample t-test for revenue
- Confidence intervals for revenue differences
- Export of summary results for spreadsheet verification
- A stakeholder-facing experiment decision

[`Lab7_AB_Verification.ipynb`](Lab7_AB_Verification.ipynb) provides a verification workflow for reviewing and confirming the A/B test statistics. [`Lab7_AB_Testing_Report.pdf`](Lab7_AB_Testing_Report.pdf) presents the complete Lab 7 findings and recommendations.

**Key libraries:** `pandas`, `numpy`, `scipy`, `statsmodels`

## Repository Structure

```text
Marketing_Analytics/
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
└── README.md
```

## Viewing and Running the Files

### Jupyter notebooks

Install the required libraries in a Python environment:

```bash
pip install pandas numpy matplotlib seaborn scipy networkx mlxtend scikit-learn shap lifetimes prophet statsmodels
```

Start Jupyter and open a notebook:

```bash
jupyter notebook
```

You can open `Lab2_improvised_Funnel_EDA.ipynb`, `Lab4_Market_Basket_Apriori.ipynb`, `Lab5_Subscription_Churn_SHAP.ipynb`, `Lab6_CLV_Prophet_Forecasting.ipynb`, or either Lab 7 notebook. The Lab 2 and Lab 4 notebooks generate their analysis data internally and write supporting CSV files to the working directory when relevant cells are executed. Lab 6 generates its synthetic transaction data and Power BI forecast inputs in `lab6_data`; run the notebook from the top, then use `customer_clv_12m_forecast.csv` and `seasonal_demand_prophet_forecast.csv` in Power BI. Run the Lab 7 notebooks from the top to generate and verify the synthetic experiment data and analysis results.

### Interactive dashboard

Open [`Lab4_Market Basket Cross-Sell Dashboard.html`](Lab4_Market%20Basket%20Cross-Sell%20Dashboard.html) directly in a browser. It is a standalone HTML dashboard and does not require a server.

### Reports and Power BI

- Open the PDF files with any PDF reader.
- Open [`Lab4_Market_Basket_PowerBI.pbix`](Lab4_Market_Basket_PowerBI.pbix) with Microsoft Power BI Desktop.
- Open [`Lab6_CLV_Prophet_PowerBI.pbix`](Lab6_CLV_Prophet_PowerBI.pbix) with Microsoft Power BI Desktop after generating the Lab 6 CSV inputs.

## Repository Status

This repository is used for academic and learning purposes. Files may be updated, revised, or expanded as course work progresses.