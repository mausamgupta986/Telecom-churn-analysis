# Telecom Customer Churn Analysis (Excel and Power BI)

**Who is leaving, why, what it costs, and what to do first.**

A decision-oriented analysis of 7,043 customers of a fictional California telecom company, delivered as a three-page Power BI dashboard and this report.

![Executive Overview dashboard](images/01-executive-overview.png)

**Key result:** 26.5% of customers churned, taking **$137K of monthly revenue (30.6%)** with them, about **$1.65M a year**. Month-to-month fiber customers (27% of the base) account for **59% of churners and 69% of lost revenue**.

**Tools:** Advanced Excel, Power BI Desktop (Power Query, DAX, data modelling) · **Dashboard PDF:** [powerbi/telecom-churn-dashboard.pdf](powerbi/telecom-churn-dashboard.pdf) · **Author:** Mausam Gupta · [LinkedIn](https://www.linkedin.com/in/mausam-gupta-38a108208)

---

## Contents

1. [Executive summary](#1-executive-summary)
2. [Business problem and objectives](#2-business-problem-and-objectives)
3. [Data](#3-data)
4. [Approach, step by step](#4-approach-step-by-step)
5. [Findings](#5-findings)
6. [Decisions and expected impact](#6-decisions-and-expected-impact)
7. [Limitations and next steps](#7-limitations-and-next-steps)
8. [Conclusion](#8-conclusion)
9. [Appendix A: DAX reference](#appendix-a-dax-reference)
10. [Appendix B: Repository and how to reproduce](#appendix-b-repository-and-how-to-reproduce)

---

## 1. Executive summary

**1,869 of 7,043 customers (26.5%) churned. They took $137K of monthly recurring revenue with them, which is 30.6% of all monthly charges and about $1.65M a year.**

Churn is highly concentrated, which makes it fixable:

- **The company is losing higher-value customers.** Churners paid $73.3 a month on average against $60.1 for retained customers, so revenue loss (30.6%) is higher than customer loss (26.5%).
- **Contract type is the dominant driver.** Month-to-month customers are 51% of the base but 88.6% of churners and 86.7% of lost revenue. Their churn rate is 45.8%, against 2.5% on two-year contracts.
- **One segment explains most of the loss.** Month-to-month customers on fiber optic are 26.7% of customers but 59.2% of churners and 68.6% of lost revenue (churn rate 58.8%).
- **The first three months are the danger zone.** 56.8% of customers with 0–3 months of tenure churned.
- **Customers leave mainly for competitors.** 45.0% of churners cite a competitor (devices, offers, data, speeds).
- **Risk remains.** $113,650 a month (36.6% of the $310,821 retained monthly revenue) comes from 1,955 active month-to-month customers who can leave at any time.

| Headline metric | Value |
|---|---|
| Customers / churned | 7,043 / 1,869 |
| Churn rate | 26.5% |
| Monthly revenue lost | $137,087 (30.6% of $447,908) |
| Annualised revenue lost | about $1.65M |
| Average monthly charge, churned vs retained | $73.3 vs $60.1 |
| Retained monthly revenue (MRR) | $310,821 |
| Revenue at risk (active month-to-month) | $113,650 a month (36.6% of retained MRR) |

**Recommended priorities** (detail in [section 6](#6-decisions-and-expected-impact)):

1. Move month-to-month customers, starting with fiber, onto 12- or 24-month plans.
2. Review Offer E, which churns at 52.9% against 6.7% for Offer A.
3. Investigate San Diego (64.9% churn, 9.9% of all churners).
4. Benchmark competitors' devices, data and offers.

---

## 2. Business problem and objectives

A telecom provider (a fictional California company in this dataset) is losing about one in four customers. Management needs to know where to act first and what is at stake. One of the questions this dataset was designed around is whether the company is losing high-value customers. The answer here is yes.

The analysis answers five questions:

| # | Question | Answered in |
|---|---|---|
| 1 | How big is churn, in customers and in revenue? | 5.4 |
| 2 | **Who** churns (contract, service, tenure, offer, payment, age)? | 5.1 |
| 3 | **Why** do customers leave? | 5.2 |
| 4 | **Where** is churn concentrated? | 5.3 |
| 5 | What should we do first, and what is it worth? | 6 |

---

## 3. Data

### 3.1 Source and structure

- **Source:** Telecom Customer Churn dataset, [Maven Analytics Data Playground](https://mavenanalytics.io/data-playground/telecom-customer-churn). A fictional California telecom company; 7,043 customers; Q2 2022. Licence: Public Domain, per the source page.
- One row per customer: **7,043 customers and 1,106 cities**. The Power BI table has 41 columns (raw columns plus calculated columns).
- Customer Status has three values: **Stayed (4,720)**, **Churned (1,869)** and **Joined (454)**.
- The data is a single snapshot with no date column, so trends over time can't be analysed.
- Also included in the repository: the data dictionary and a zip code population table.

### 3.2 Key fields

| Group | Fields used |
|---|---|
| Customer | Customer ID, Gender, Age, Married, Number of Dependents, City |
| Service | Internet Service, Internet Type, Unlimited Data, Contract, Offer, Payment Method |
| Billing | Monthly Charge, Total Charges, Total Refunds, Total Revenue |
| Tenure | Tenure in Months |
| Outcome | Customer Status, Churn Category, Churn Reason |

### 3.3 Definitions

| Term | Definition |
|---|---|
| Churn rate | Churned customers ÷ all customers (including those who joined) |
| Retained | Customers who stayed or joined |
| MRR lost | Sum of Monthly Charge for churned customers |
| Retained MRR | Sum of Monthly Charge for retained customers |
| Revenue at risk | Monthly Charge of retained customers on month-to-month contracts |
| Annualised revenue lost | MRR lost × 12 (an estimate, because charges are a monthly snapshot) |

---

## 4. Approach, step by step

### Step 1: Review and clean the raw data in Excel
Reviewed the raw file in Excel for duplicate records, missing values, outliers and inconsistent formats, and standardised formats before loading. Findings: no duplicate customers (7,043 unique Customer IDs in 7,043 rows) and 120 customers with a negative Monthly Charge, handled as described in Step 3.

### Step 2: Load and profile the data
Loaded the customer table with Power Query. Checked row counts, data types, distinct values per column and blanks, and confirmed that Customer ID is unique.

### Step 3: Check data quality

| Check | Finding | Handling |
|---|---|---|
| Negative Monthly Charge | 120 customers (1.7%), values from -$1 to -$10, total -$650 (0.15% of monthly charges). Most (77) have no offer recorded, and Total Refunds is $0, so the data can't confirm the cause. | Kept as reported. Removing them would change total monthly charges from $447.9K to $448.6K. |
| Churn Reason and Category | Meaningful only for churned customers | Reason visuals filtered to Customer Status = Churned |
| City granularity | 1,106 cities, 1,006 with fewer than 10 customers, median 4 | City rankings use a minimum of 30 customers (18 cities qualify) |
| Small age group | Age 80+ has only 66 customers | Shown with a caution note |
| No dates | Single snapshot | No trend analysis; stated as a limitation |

### Step 4: Build the data model
One fact table (`Factcustomer`, 7,043 rows) related one-to-many, with single-direction filtering, to dimension tables for Gender, City, Contract, Customer Status, Payment Method, Internet Type and Offer.

### Step 5: Create columns and measures
- Calculated columns: `Tenure Band` (0–3, 4–6, 7–12, 13–24, 25–48, 49+ months) with a sort column, age bands, and `Billing Type`.
- Measures for churn rate, revenue lost, revenue at risk and average charge. Full code is in [Appendix A](#appendix-a-dax-reference).
- Every analytical visual uses **rates, not raw counts**, so groups of different sizes can be compared fairly.

### Step 6: Analyse
Compared the churn rate, share of churners and share of lost revenue for each segment against the 26.5% company average, then ranked drivers by how much revenue they explain. Results are in [section 5](#5-findings).

### Step 7: Design the dashboard
Three pages in a "headline, then who, then why and what to do" flow, on a 1920×1080 canvas:

| Page | Purpose | Content |
|---|---|---|
| **1. Executive Overview** | The answer in 10 seconds | Four KPI cards (total customers, churned customers, churn rate, monthly revenue lost), churn rate by contract, internet type and tenure, and a one-bar view of churn reasons |
| **2. Churn Deep Dive** | Who churns | Four rate-based charts (age group, offers, internet service, city), each titled with its takeaway |
| **3. Revenue & Insights** | Cost, causes and actions | Revenue impact panel, churn and revenue by segment, and four recommended actions |

![Executive Overview](images/01-executive-overview.png)
![Churn Deep Dive](images/02-churn-deep-dive.png)
![Revenue and Insights](images/03-revenue-and-insights.png)

### Step 8: Turn findings into decisions
Sized each recommendation with a transparent scenario (a 5-point drop in churn within the target segment) and attached a KPI to each. See [section 6](#6-decisions-and-expected-impact).

---

## 5. Findings

Company average churn rate: **26.5%**. Segments below are compared against it.

### 5.1 Who churns

**Contract, internet type and service combination**

| Segment | Customers | Churn rate | Share of all churners | Share of MRR lost |
|---|---:|---:|---:|---:|
| Month-to-month | 3,610 | 45.8% | 88.6% | 86.7% |
| One year | 1,550 | 10.7% | 8.9% | 10.3% |
| Two year | 1,883 | 2.5% | 2.6% | 3.0% |
| Fiber optic | 3,035 | 40.7% | 66.1% | 78.3% |
| Cable | 830 | 25.7% | 11.4% | 9.3% |
| DSL | 1,652 | 18.6% | 16.4% | 10.8% |
| No internet | 1,526 | 7.4% | 6.0% | 1.6% |
| **Month-to-month + fiber** | **1,882** | **58.8%** | **59.2%** | **68.6%** |

**Tenure**

| Tenure | Customers | Churn rate | Share of all churners |
|---|---:|---:|---:|
| 0–3 months | 1,051 | 56.8% | 31.9% |
| 4–6 months | 419 | 44.6% | 10.0% |
| 7–12 months | 716 | 35.3% | 13.5% |
| 13–24 months | 1,024 | 28.7% | 15.7% |
| 25–48 months | 1,594 | 20.4% | 17.4% |
| 49+ months | 2,239 | 9.5% | 11.4% |

55.5% of churners (1,037) leave within the first 12 months.

**Offer and payment method**

| Segment | Customers | Churn rate | Share of all churners |
|---|---:|---:|---:|
| Offer E | 805 | 52.9% | 22.8% |
| No offer | 3,877 | 27.1% | 56.2% |
| Offer D | 602 | 26.7% | 8.6% |
| Offer C | 415 | 22.9% | 5.1% |
| Offer B | 824 | 12.3% | 5.4% |
| Offer A | 520 | 6.7% | 1.9% |
| Mailed check | 385 | 36.9% | 7.6% |
| Bank withdrawal | 3,909 | 34.0% | 71.1% |
| Credit card | 2,749 | 14.5% | 21.3% |

**Age:** churn is 14–25% for customers under 60, 30.6% for the 60s and 41.6% for customers aged 70 and over (778 customers). Gender shows no meaningful difference (26.9% vs 26.2%).

### 5.2 Why customers leave

| Churn category | Share of churners |
|---|---:|
| **Competitor** | **45.0%** |
| Dissatisfaction | 17.2% |
| Attitude (staff or provider) | 16.8% |
| Price | 11.3% |
| Other | 9.7% |

Top individual reasons (churned customers): better devices at a competitor (313), better competitor offer (311), attitude of support person (220), don't know (130), more data at a competitor (117), faster competitor download speeds (100), attitude of service provider (94), price too high (78).

### 5.3 Where churn is concentrated

Cities with at least 30 customers (18 of 1,106 qualify):

| City | Customers | Churned | Churn rate | Share of all churners |
|---|---:|---:|---:|---:|
| San Diego | 285 | 185 | 64.9% | 9.9% |
| Fallbrook | 43 | 26 | 60.5% | 1.4% |
| Temecula | 38 | 22 | 57.9% | 1.2% |
| Los Angeles (for comparison) | 293 | 78 | 26.6% | 4.2% |

Three cities are clear outliers; the rest of the top 10 sits at 27–33%, close to the company average. Rankings without a minimum customer count are misleading, because cities with 2–4 customers show "100% churn".

### 5.4 Revenue impact

| Metric | Value |
|---|---:|
| Total monthly charges | $447,908 |
| Monthly revenue lost | $137,087 |
| Share of revenue lost vs share of customers lost | 30.6% vs 26.5% |
| Annualised revenue lost | $1,645,040 |
| Retained MRR | $310,821 |
| Revenue at risk (active month-to-month) | $113,650 (36.6% of retained MRR) |
| Of which active month-to-month + fiber | $66,562 (775 customers) |

---

## 6. Decisions and expected impact

Scenario used for sizing: **churn in the target segment falls by 5 percentage points, all else equal**. Monthly values use the average monthly charge of that segment's churners. These are illustrations for prioritisation, not forecasts.

| # | Decision | Evidence | Scenario impact | KPI to track |
|---|---|---|---|---|
| 1 | **Move month-to-month customers to 12- or 24-month plans**, starting with fiber (incentive: discount, free device upgrade or price lock) | 45.8% churn vs 10.7% on one-year and 2.5% on two-year plans; 88.6% of churners; $113,650 a month at risk | About 180 customers, **$13.0K a month, $155K a year** (fiber-only: about 94 customers, $8.0K a month) | Month-to-month share of base; churn rate of month-to-month |
| 2 | **Review Offer E** (terms, eligibility, targeting) | 52.9% churn vs 6.7% for Offer A; 22.8% of churners | About 40 customers, **$2.5K a month, $30K a year** | Offer E churn rate |
| 3 | **Investigate San Diego**, with Fallbrook and Temecula (network quality, local competitor activity, service issues) | 64.9% churn; 9.9% of churners; $13.5K MRR lost | About 14 customers, **$1.0K a month, $12K a year** | San Diego churn rate |
| 4 | **Benchmark devices, data and offers against competitors** | 45.0% of churners (841) cite a competitor | Not sized | Share of churners citing a competitor |

Notes:
- Segments overlap (fiber is inside month-to-month), so **scenarios are not additive**.
- Decision 1 has the largest impact and the clearest target, so it comes first.
- Offer E and payment-method patterns are associations. They may reflect which customers are offered Offer E or which payment method they choose. Test with a small pilot before changing terms.

---

## 7. Limitations and next steps

**Limitations**
- Single snapshot with no dates: no trend, seasonality or cohort analysis.
- Findings describe associations, not proven causes.
- Churn reasons are recorded per churned customer, and 7% (130) are "Don't know".
- Monthly Charge is a snapshot. "Annualised" assumes the loss lasts 12 months.
- 120 customers have a negative monthly charge whose cause is unconfirmed (impact: 0.15% of revenue).
- Small groups (age 80+, small cities) are volatile.
- The data describes a fictional company, so the recommendations demonstrate the method rather than guide a real business.
- Dimension tables are single-column lists derived from the fact table; a production model would carry attributes and hierarchies.

**Next steps**
1. Add dates (signup and churn date) to track trends and cohort retention.
2. Test a 90-day onboarding programme, because 56.8% of customers churn in months 0–3.
3. Fit a churn-risk model (logistic regression or gradient boosting) to rank drivers and score the 1,955 at-risk month-to-month customers.
4. Run an A/B test of the contract-upgrade incentive before any roll-out.
5. Refresh the dashboard on a schedule and track the KPIs in section 6.

---

## 8. Conclusion

Churn at this telecom provider is **concentrated, expensive and largely predictable**. One in four customers leaves, and because leavers pay more than average, almost a third of monthly revenue goes with them: **$137K a month, about $1.65M a year**.

Most of that loss comes from a narrow group. Month-to-month customers account for nearly nine in ten churners, and month-to-month fiber customers (27% of the base) account for 59% of churners and 69% of lost revenue. Customers are most vulnerable in their first three months, mostly leave for competitors, and one city (San Diego) and one offer (Offer E) stand out.

The priority is clear: **move month-to-month customers, starting with fiber, onto longer contracts**, then review Offer E, investigate San Diego and benchmark competitors. With $113,650 a month still sitting on month-to-month contracts, this is where retention effort pays back first. Progress is tracked with the KPIs in section 6, and the next analytical step is adding dates and a churn-risk model to move from describing churn to predicting it.

---

## Appendix A: DAX reference

**Calculated columns** (on `Factcustomer`)

```DAX
Tenure Band =
SWITCH(
    TRUE(),
    Factcustomer[Tenure in Months] <= 3,  "0–3 months",
    Factcustomer[Tenure in Months] <= 6,  "4–6 months",
    Factcustomer[Tenure in Months] <= 12, "7–12 months",
    Factcustomer[Tenure in Months] <= 24, "13–24 months",
    Factcustomer[Tenure in Months] <= 48, "25–48 months",
    "49+ months"
)

Tenure Band Sort =
SWITCH(
    TRUE(),
    Factcustomer[Tenure in Months] <= 3,  1,
    Factcustomer[Tenure in Months] <= 6,  2,
    Factcustomer[Tenure in Months] <= 12, 3,
    Factcustomer[Tenure in Months] <= 24, 4,
    Factcustomer[Tenure in Months] <= 48, 5,
    6
)

Billing Type =
IF(Factcustomer[Monthly Charge] < 0, "Credit (negative bill)", "Regular")
```

Set `Tenure Band` to sort by `Tenure Band Sort`.

**Measures**

```DAX
Total customers = COUNTROWS(Factcustomer)

Churned Customers =
CALCULATE(DISTINCTCOUNT(Factcustomer[Customer ID]), Factcustomer[Customer Status] = "Churned")

Churn Rate = DIVIDE([Churned Customers], [Total customers])

Churn Rate (min 30 customers) =
IF([Total customers] >= 30, [Churn Rate])

Total Monthly Charges = SUM(Factcustomer[Monthly Charge])

Monthly Revenue Lost =
CALCULATE([Total Monthly Charges], Factcustomer[Customer Status] = "Churned")

Revenue Lost % = DIVIDE([Monthly Revenue Lost], [Total Monthly Charges])

Annualised Revenue Lost = [Monthly Revenue Lost] * 12

MRR Retained =
CALCULATE([Total Monthly Charges], Factcustomer[Customer Status] <> "Churned")

Revenue at Risk (Month-to-Month) =
CALCULATE(
    [Total Monthly Charges],
    Factcustomer[Customer Status] <> "Churned",
    Factcustomer[Contract] = "Month-to-Month"
)

Revenue at Risk % = DIVIDE([Revenue at Risk (Month-to-Month)], [MRR Retained])

Avg Charge Churned =
CALCULATE(AVERAGE(Factcustomer[Monthly Charge]), Factcustomer[Customer Status] = "Churned")

Avg Charge Retained =
CALCULATE(AVERAGE(Factcustomer[Monthly Charge]), Factcustomer[Customer Status] <> "Churned")

Churn Category Share =
DIVIDE(
    [Churned Customers],
    CALCULATE([Churned Customers], REMOVEFILTERS(Factcustomer[Churn Category]))
)

Credit Customers =
CALCULATE([Total customers], Factcustomer[Monthly Charge] < 0)
```

Format `Churn Rate`, `Revenue Lost %`, `Revenue at Risk %` and `Churn Category Share` as Percentage (1 decimal), and the revenue measures as Currency.

**Validation values** (what the measures should return with no filters)

| Measure | Expected |
|---|---:|
| Total customers | 7,043 |
| Churned Customers | 1,869 |
| Churn Rate | 26.5% |
| Monthly Revenue Lost | $137,087 |
| Revenue Lost % | 30.6% |
| MRR Retained | $310,821 |
| Revenue at Risk (Month-to-Month) | $113,650 |
| Revenue at Risk % | 36.6% |
| Avg Charge Churned / Retained | $73.3 / $60.1 |

---

## Appendix B: Repository and how to reproduce

```
Telecom-churn-analysis/
├── README.md                          <- this report
├── powerbi/
│   ├── telecom-churn-dashboard.pbix
│   └── telecom-churn-dashboard.pdf
├── images/
│   ├── 01-executive-overview.png
│   ├── 02-churn-deep-dive.png
│   └── 03-revenue-and-insights.png
└── data/
    ├── telecom_customer_churn.csv
    ├── telecom_data_dictionary.csv
    └── telecom_zipcode_population.csv
```

To reproduce:
1. Download the repository and open `powerbi/telecom-churn-dashboard.pbix` in Power BI Desktop.
2. If the data refresh fails, go to **Transform data > Data source settings** and point the source to the customer data file in the `data/` folder.
3. Refresh and compare the measure values with the validation table in Appendix A.

---

*Author: Mausam Gupta · [LinkedIn](https://www.linkedin.com/in/mausam-gupta-38a108208)*
