# Dataset 2: Customer Churn (`customer_churn_eda.csv`)

**SYNTHETIC DATA.** Imaginary telecom/internet provider in Rwanda. These are not real customers.

**One row = one customer** (intended; some rows are accidental duplicates). Size: about 5,040 rows x 21 columns.
**Churn definition (synthetic):** `churn` = "Yes" if the customer cancelled their service during the 3 months after the snapshot date; "No" if they stayed.

| Column | Meaning | Type / units | Possible values |
|---|---|---|---|
| customer_id | Customer identifier | text | CUST-00001 ... |
| gender | Customer gender | text | Female, Male (labels may vary) |
| age | Age in years | number | adults, 18+ |
| senior_citizen | Whether age is 65 or above (as originally generated) | 0/1 | 0 = no, 1 = yes |
| region | Region of residence | text | Kigali, Northern, Southern, Eastern, Western |
| partner | Has a partner | text | Yes, No |
| dependents | Has dependents | text | Yes, No |
| tenure_months | Months as a customer | integer | 0-72 |
| contract_type | Contract length | text | Month-to-month, One year, Two year (labels may vary) |
| service_type | Main service | text | Mobile Data, Home Fiber, Mobile + Fiber, Fixed Wireless |
| tech_support | Subscribes to tech-support add-on | text | Yes, No |
| streaming_addon | Subscribes to streaming add-on | text | Yes, No |
| monthly_charges_usd | Current monthly bill | USD | positive |
| total_charges_usd | Approximate total billed over the customer's life | USD | positive; blank for 0-month tenure |
| payment_method | How the customer pays | text | Mobile Money, Bank Transfer, Credit Card, Cash at Agent |
| paperless_billing | Uses paperless billing | text | Yes, No |
| support_calls_6m | Customer-service calls in last 6 months | count | 0 or more |
| avg_monthly_data_gb | Average monthly data usage | GB | positive |
| late_payments_12m | Late payments in last 12 months | count | 0 or more |
| satisfaction_score | Survey score (not every customer answered) | 1-5 | 1 = very unhappy, 5 = very happy |
| churn | Churn status (target) | text | Yes, No |

**Source/licence:** none (synthetic). Free to use.
**Generation:** customer attributes sampled from distributions; churn drawn from a probability that depends on several attributes plus random noise, so no single column determines churn. Data-quality issues were then injected.
**Limitations:** relationships are invented and are not evidence about real customers; demographics are simplified; charges and usage are plausible but made up; no time dimension besides tenure.

**Data-quality categories to look for:** missing values in several columns (some missing for a business reason, some not), duplicate customers, inconsistent labels, impossible or extreme values. Locations/counts are not disclosed.

**Possible EDA questions (not answered)**
- What is the overall churn rate, and how does it vary by contract, service, region, payment method or demographics?
- How do tenure, monthly charges and usage differ between churned and retained customers?
- Are support calls, late payments or satisfaction related to churn? Does missing satisfaction matter?
- How do numeric variables relate to each other (correlations, pairs)?
- Does total_charges roughly agree with tenure and monthly charges?
- Which columns have outliers or impossible values and how should you handle them?
- Are combinations of features (e.g. contract and tenure) informative about churn?


