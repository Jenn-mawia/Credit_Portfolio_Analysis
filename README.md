# Credit Portfolio Analysis — MoPhones Case Study

An end-to-end analysis of a smartphone-financing credit portfolio: **portfolio health**, **customer experience × credit outcomes**, and **data quality** — with actionable, evidence-based recommendations for a non-technical stakeholder (e.g. a Chief Credit Officer).

> **TL;DR** — The loan book grew 2.3x in a year while arrears grew faster; the single strongest risk signal in the data is *missing demographic records* (loans with no record default ~3x more often); and customer dissatisfaction is driven by operational failures (wrongful phone locks, support friction) — not by being in arrears.

---

## Table of Contents

- [Business Context](#business-context)
- [Repository Structure](#repository-structure)
- [The Data](#the-data)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
  - [1. Portfolio Health](#1-portfolio-health)
  - [2. Where the Risk Lives](#2-where-the-risk-lives)
  - [3. Customer Experience × Credit Outcomes](#3-customer-experience--credit-outcomes)
  - [4. Data Quality](#4-data-quality)
- [Recommendations](#recommendations)
- [Proposed Data Model](#proposed-data-model)
- [How to Run](#how-to-run)
- [Tools Used](#tools-used)
- [Limitations](#limitations)
- [Author](#author)
- [License](#license)

---

## Business Context

MoPhones offers premium refurbished smartphones to customers through installment-based credit plans (micropayments), managing each account through the repayment period. The company is still developing its analytics and reporting capabilities.

This analysis answers three questions posed in the case brief:

| # | Question | Weight |
|---|----------|--------|
| Q1 | Which 3–5 metrics best track credit portfolio performance over time, and which segment's risk behaviour differs meaningfully from the average? | 40% |
| Q2 | Is there a relationship between credit performance and customer satisfaction (NPS)? Where is the tension between collections effectiveness and customer experience? | 35% |
| Q3 | What data limitations exist, and what 2–3 specific improvements would make ongoing monitoring easier? | 25% |

---

## Repository Structure

```
Credit_Portfolio_Analysis/
├── Data/                            # Source datasets (5 credit snapshots, demographics, NPS)
├── images/                          # Charts referenced in this README
├── moPhones.ipynb                   # Full analysis notebook (cleaning → EDA → Q1–Q3)
├── MoPhones_Review.pptx             # 12-slide stakeholder deck (CCO-facing)
├── MoPhones_Review.pdf              # PDF version of the deck
├── MoPhones_data_model.drawio       # Editable proposed data model (dbt-style DAG)
├── MoPhones_data_model.drawio.pdf   # PDF export of the data model
├── LICENSE
└── README.md
```

---

## The Data

Three data sources, covering **January – December 2025**:

| Source | Grain | Contents |
|---|---|---|
| **Credit portfolio snapshots** (5 CSVs) | one row per (loan, snapshot date) | Balance, arrears, days past due, account status, payment fields — point-in-time views at 1 Jan, 31 Mar, 30 Jun, 30 Sep, 30 Dec |
| **Sales & customer data** (Excel, 4 sheets) | one row per loan | Sales details (product, price, seller, business model), Gender, Date of Birth, Income streams |
| **NPS survey responses** (Excel) | one row per response | NPS score (0–10) plus follow-up questions on payment delays, phone locks, and support experience — 4,129 responses, Apr–Dec 2025 |

The grain of the analysis is the **loan** (there is no customer identifier in the data — one phone, one loan).

Two derived fields were built per the case brief:
- **Age band** — computed from DOB *at each snapshot's reporting date*, grouped into 18–25, 26–35, 36–45, 46–55, 55+
- **Average monthly income** — sum of the three income streams (Persons + Banks + Paybills Received) ÷ Duration, banded from *Below 5,000* to *150,000+* KES

---

## Methodology

The notebook follows a standard analytical workflow, with every decision and assumption documented inline next to the code that implements it:

1. **Data understanding** — schemas, grain, join keys, and the data dictionary *before* touching anything. This caught early traps: `CUSTOMER_AGE` is actually *loan* age in days (not person age), and the DOB sheet's join key is `'Loan Id '` with a trailing space.
2. **Data cleaning** — per-table treatment of Excel row-padding (all demographic sheets padded to 1,048,575 rows), duplicate Loan IDs (kept first occurrence), inconsistent encodings (`Male/M/F/Female`, `KENYAN/CITIZEN/Kenyan`, two date formats in one column), and definition-driven null handling (e.g. `PAYMENT_AMOUNT` null = "no payment event that day" → fill 0; `RETURN_DATE` null = "not returned" → keep, it carries meaning).
3. **Preprocessing & enrichment** — a star-style structure: a **customer dimension** (one row per loan: sales + gender + DOB + income + latest NPS) kept separate from the **credit fact table** (loan × snapshot), joined only when demographic context is needed.
4. **Exploratory data analysis** — univariate distributions, demographic-coverage diagnosis, cardinality checks, and bivariate/correlation analysis. The coverage diagnosis distinguishes *"matched but blank"* from *"never matched"* missingness — a distinction that turned out to be the most important finding in the whole analysis.
5. **Q1–Q3 analysis** — built directly on the EDA findings, using a **matched-sample benchmark** for all segment comparisons (loans with vs. without demographic data behave so differently that a full-portfolio average would be misleading).

---

## Key Findings

### 1. Portfolio Health

Four metrics were selected — chosen for judgement, not volume:

| Metric | Definition | Why |
|---|---|---|
| **PAR 30+** | % of open book 30+ days past due | Industry-standard arrears measure |
| **PAR 90+** | % of open book 90+ days past due | Separates recoverable from effectively-lost |
| **FPD rate** | First-payment defaults ÷ total originated | Early-warning on credit-decision quality |
| **Return rate** | Device returns ÷ total originated | Captures the CX-side failure mode |

![Portfolio composition and credit quality trend across 2025](images/q1_portfolio_overview.png)

**The book grew 2.3x (8,935 → 20,742 loans) while PAR 30+ climbed from ~37% to ~46% of the open book.** PAR 90+ alone reached ~38% — most of the delinquency is deeply entrenched, not early-stage. Meanwhile FPD (~5.5%) and return rates (~8.4%) held flat all year.

**Interpretation: underwriting is holding up — the problem is that bad loans never leave the book.** The deterioration comes from accumulation, not from worse new lending.

### 2. Where the Risk Lives

The single strongest risk signal in the data is not income, age, or product — it's whether a demographic record exists at all:

![Loans without demographics default nearly 3x more often](images/demo_risk_gap.png)

Loans with **no demographic record** run at **~84% PAR 30+** versus **~30%** for loans with matched records — a 54-point gap, larger than any gap found between income, age, or product segments.

Within the matched half of the book, **income dominates age** as a risk signal:

![PAR 30+ by age band and income band](images/q1_segments.png)

The **KES 10,000–29,999/month** band runs ~37% PAR 30+ — about 8 points above the matched-sample average — while customers earning above KES 50,000/month sit at 23–26%. This is the classic affordability trap: a device priced near the top of what monthly income can support is brittle to any income shock. Age shows a gentler U-shape (18–25 and 55+ elevated; 46–55 lowest).

### 3. Customer Experience × Credit Outcomes

The counter-intuitive finding: **payment behaviour and satisfaction are almost decoupled.**

![NPS distribution by account status and the wrongful-lock gap](images/q2_nps_tension.png)

Customers 30+ days in arrears score NPS **+2** — barely below Active customers (**+10**). First-payment defaulters score **+17**, *higher* than current-paying customers. The only dramatic outlier is Return (**−47**).

So what *does* drive dissatisfaction? Operational failures:

![NPS gap by complaint type](images/complaint_gaps.png)

The sharpest tension between collections effectiveness and customer experience is the **wrongful phone lock**: **13% of surveyed customers** report their phone was locked *despite paying on time*. Those customers score **NPS −14 vs +17** for everyone else — a 31-point gap on a single operational issue.

Most damning: the complaint rate is *highest among Paid Off customers (41%)* — people who have already finished paying. If the lock mechanism worked correctly, that rate should be near zero. This is strong evidence of a false-positive defect in the auto-lock logic, not customer misunderstanding.

### 4. Data Quality

![Nearly 4 in 10 loans have no demographic record at all](images/demo_completeness.png)

The missing-data diagnosis split every gap into *"matched but blank"* (the loan is in the demographic table but the field is empty) versus *"never matched"* (the loan never reached the demographic database at all):

| Field | Missing | Matched but blank | Never matched |
|---|---:|---:|---:|
| Gender | 10,244 | 0 | 10,244 |
| DOB / age | 9,566 | 42 | 9,524 |
| Income | 10,131 | 0 | 10,131 |
| NPS | 17,341 | 133 | 17,208 |

**Nearly every missing value is "never matched."** This is a **system integration failure, not a data-entry problem** — 39% of loans (8,779 of 20,740 in December) are being originated without the demographic onboarding step completing at all.

Other issues found and documented in the notebook: additive-only snapshots (closed loans never leave, inflating cumulative metrics and blocking roll-rate/vintage analysis), duplicate Loan IDs in every demographic sheet (4,399 Gender / 2,345 DOB / 1,276 Income), inconsistent categorical encodings, misleading column names, and Excel files padded to the 1,048,575-row limit.

---

## Recommendations

| # | Recommendation | Evidence | How to measure success |
|---|---|---|---|
| **1** | **Make demographic capture a mandatory, gated step at loan origination** — a loan cannot activate without a matched demographic record | 39% of loans have no record; those loans default ~3x more often | Weekly *match rate* KPI (loans originated with demographic records created in the same period) — target 100% |
| **2** | **Audit the auto-lock mechanism against the payment ledger** — reconcile every lock event against confirmed payments; add a 72-hour reconciliation grace period and SMS pre-warning before any lock | 13% wrongful-lock rate, 31-point NPS gap, 41% complaint rate among *Paid Off* customers | Wrongful-lock false-positive rate <1% among paid-up customers; re-survey locked customers at 90 days targeting NPS recovery from −14 toward +17 |
| **3** | **Add a timestamped event log alongside the snapshots** (payments, status transitions, lock/unlock actions) and **standardise keys & categorical vocabularies at ingestion** | Snapshot-only structure blocks roll-rate, cure-rate, and vintage analysis; inconsistent keys/encodings force per-analysis cleanup | Monthly flow-rate report (Current→30→60→90 DPD, cure rates); <5 format inconsistencies per quarterly data audit |

Collections tactics also follow directly from the findings: **prioritise the 1–30 DPD bucket over the 90+ bucket** (38% of the book is already 90+ days past due and largely uncurable — early contact is where recovery hours pay off and where customer experience is least damaged).

---

## Proposed Data Model

A staging → intermediate → marts structure (dbt-style) that operationalises the recommendations above:

![Proposed data model: staging → intermediate → marts](images/erd_dag.png)

- **Staging** — one model per source, 1:1 with raw, typed and cleaned (standardised gender/citizenship, parsed DOB, unified key naming)
- **Intermediate** — derived business logic: `int_customer_enriched` (age/income bands + a `demographic_complete` flag), `int_loan_events` (DPD buckets, status-change flags, roll-rate indicators), `int_nps_latest` (de-duped to latest response, with `has_lock_complaint` derived)
- **Marts** — `fct_portfolio_daily` (time-series dashboards), `dim_customer` (SCD Type 2), `fct_customer_experience` (NPS × credit status, powering the CX-vs-collections monitoring)

The editable source is in [`MoPhones_data_model.drawio`](MoPhones_data_model.drawio) — open it at [app.diagrams.net](https://app.diagrams.net) or with the VS Code Draw.io extension.

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Jenn-mawia/Credit_Portfolio_Analysis.git
   cd Credit_Portfolio_Analysis
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl jupyter
   ```
3. Launch the notebook:
   ```bash
   jupyter notebook moPhones.ipynb
   ```
4. Run all cells top to bottom. The notebook expects the source files in the `Data/` directory and is fully reproducible — every cleaning decision, assumption, and derived field is documented inline next to the code that implements it.

---

## Tools Used

| Tool | Purpose |
|---|---|
| **Python (pandas, NumPy)** | Data cleaning, preprocessing, and analysis |
| **Matplotlib / Seaborn** | Visualisations |
| **Jupyter Notebook** | Reproducible analysis with inline reasoning |
| **PowerPoint** | 12-slide stakeholder deck for a non-technical audience |
| **draw.io** | Editable data-model diagram |

---

## Limitations

Stated openly, because honest limitations are part of the analysis:

- **Segment findings only generalise within the matched sample.** The ~40% of loans without demographics — the higher-risk half — can be described but not segmented. This is why closing the data gap is the top recommendation rather than a footnote.
- **No customer identifier exists**, so the analysis grain is the loan. Repeat customers cannot be identified or consolidated.
- **The snapshot-only structure blocks flow metrics.** Roll rates, cure rates, and vintage curves all need timestamped event data that doesn't exist yet.
- **The wrongful-lock finding relies on customer self-report** (survey responses). The recommended audit — reconciling lock events against the payment ledger — is the way to validate it with system data.
- **NPS coverage starts in April 2025**, so the January snapshot has no contemporaneous satisfaction data; 597 duplicate survey responses were de-duplicated to each loan's latest response.

---

## Author

**Jenipher Mawia**
Data Science & Analytics · Nairobi, Kenya
[GitHub](https://github.com/Jenn-mawia)

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
