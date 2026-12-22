# Customer Churn: Exploratory Data Analysis

An exploratory data analysis (EDA) of a **synthetic** customer dataset for an imaginary telecom/internet provider in Rwanda (mobile data, home fiber, fixed wireless and combined plans). The customers are not real. The project cleans the data and examines which customer and service characteristics are associated with churn, meaning customers who left the service.

## Objectives

- Understand the structure and content of the dataset.
- Find and fix data quality problems, and record each decision and its reason.
- Describe each variable on its own.
- Examine which variables are associated with churn.

This is a descriptive analysis. No predictive model is built, and the results show associations, not causes. Because the data is synthetic, the findings describe patterns in the generated data and should not be applied to a real business.

## Dataset

`customer_churn_eda.csv` has 5,040 rows and 21 columns. After removing 40 exact duplicate rows there are 5,000 rows, one per unique `customer_id`.

| Group | Columns |
|---|---|
| Customer profile | `customer_id`, `gender`, `age`, `senior_citizen`, `region`, `partner`, `dependents` |
| Account and service | `tenure_months`, `contract_type`, `service_type`, `tech_support`, `streaming_addon`, `payment_method`, `paperless_billing` |
| Billing and usage | `monthly_charges_usd`, `total_charges_usd`, `avg_monthly_data_gb`, `late_payments_12m` |
| Service experience | `support_calls_6m`, `satisfaction_score` |
| Target | `churn` (Yes / No) |

The data is synthetic. The time period covered, the definition of churn and how the data was generated are not documented.

## Technologies

Python with Jupyter Notebook and these libraries: `numpy`, `pandas`, `matplotlib`, `seaborn` and `scipy` (chi-square and Mann-Whitney tests).

The notebook was last run with pandas 3.0.6, numpy 2.5.4, matplotlib 3.11.2, seaborn 0.13.2 and scipy 1.18.1.

## Project structure

```
.
├── customer_churn.ipynb    # Full EDA notebook, executed with outputs
├── customer_churn_eda.csv     # Raw dataset (not modified)
├── EDA_Report.docx            # Written report of the analysis
└── README.md
```

The raw CSV is never overwritten. All cleaning is done on a copy (`df_eda`) inside the notebook.

## Main EDA activities

1. **Data structure:** shape, column names and data types.
2. **Duplicates:** removed 40 exact duplicate rows.
3. **Missing values:** `satisfaction_score` 12.0%; `age`, `payment_method` and `avg_monthly_data_gb` 2.0% each; `total_charges_usd` 1.9%.
4. **Cleaning:**
   - standardised gender, contract type and payment method labels;
   - set impossible ages (-1, 0, 7, 150, 999) to missing;
   - divided six monthly charges above $100 by 10, because they were about ten times the amount implied by each customer's total charges and tenure;
   - filled total charges with monthly charges × tenure;
   - filled data usage with the median of the customer's service type;
   - labelled missing payment methods "Unknown";
   - left missing satisfaction scores unfilled.
5. **Single-variable analysis:** frequency tables, bar charts, histograms, summary statistics and box plots.
6. **Churn versus categorical variables:** chi-square tests with Cramér's V and a Bonferroni correction.
7. **Churn versus numeric variables:** Mann-Whitney U tests with rank-biserial effect sizes and a Bonferroni correction, plus churn rates by tenure, support calls and satisfaction.
8. **Several variables together:** Spearman correlation matrix and churn rate by contract type and tenure band.

## Important findings

These describe the synthetic dataset, not real customers.

- 29.9% of the 5,000 customers churned.
- Contract type is the strongest categorical factor: churn is 43.4% on month-to-month, 18.6% on one-year and 7.2% on two-year contracts.
- Tenure is the strongest numeric factor: churn is about 45% in the first year and 8% after four years.
- New month-to-month customers are the main risk group (about 47-49% churn in their first year).
- Lower satisfaction and more support calls are associated with higher churn, with smaller effects.
- Service type, tech support and paperless billing are only weakly associated with churn. Region, gender, age, senior status, partner and dependents show no reliable association.

## Setup and usage

1. Download or clone the repository and open a terminal in the project folder.
2. Create and activate a virtual environment (optional):

   ```bash
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   ```

3. Install the dependencies:

   ```bash
   pip install numpy pandas matplotlib seaborn scipy jupyter
   ```

4. Start Jupyter from the project folder and open the notebook. The notebook reads `customer_churn_eda.csv` by relative path, so it must be run from the folder that contains the CSV.

   ```bash
   jupyter notebook customer_reviewed.ipynb
   ```

5. Choose **Kernel → Restart & Run All** to reproduce every table and figure.

## Limitations

- The data is synthetic: the customers and provider are imaginary, so the patterns reflect how the data was generated and cannot be generalised to a real business.
- The data is observational in structure, so associations are not proof of cause.
- It is not known whether satisfaction, support calls and late payments were recorded before customers left.
- The time period, churn definition and generation method are not documented, so the 29.9% rate cannot be read as a monthly or yearly rate.
- Tenure and churn are linked by construction, because leaving stops tenure from growing.
- The correction of six monthly charges and the filling of missing values are assumptions that cannot be checked against real records. The unusual counts at age 18 (237 customers) and tenure 72 months (246 customers) may come from limits used when generating the data; this is not confirmed.

## Conclusion

After cleaning, the analysis shows that churn is concentrated among customers on month-to-month contracts and customers with short tenure, with lower satisfaction and repeated support calls adding a smaller signal. Customer demographics and region did not distinguish who churned. Because the data is synthetic, the results illustrate the EDA process rather than real customer behaviour, and the analysis cannot show what causes customers to leave. See `EDA_Report.docx` for the full write-up.
