# Chicago Cancer Center: Performance Analytics

A Power BI case study analyzing one fiscal year of a medical oncology practice to answer a real operating question: **should the practice consolidate clinic locations, add oncologists, or both?**

Built end to end. Raw CSV to cleaned star-schema model to a three-page interactive dashboard that scores the practice overall, by oncologist, and by location.

---

## TL;DR: the story in five numbers

- **$14.5M** in payments across the year, but revenue fell **18%** from Q2 2021 to Q1 2022.
- **8,267** unique patients seen. Volume declined every quarter.
- **2 oncologists retired** and their volume vanished. One new hire is ramping but has not filled the gap.
- **Payer mix is eroding.** Medicare rose from 67% to 72% of patients while Commercial, which pays nearly twice as much per patient, slipped.
- The obvious cut is not obvious. **Location 3 is the smallest site but earns the most per patient.**

The practice is shrinking. The question is not whether to act. It is which lever to pull.

---

## The business problem

Chicago Cancer Center (CCC) is a medical oncology practice weighing two moves: consolidating clinic locations and adding oncologists. Leadership needed a performance scorecard and a read on volume and revenue trends before deciding.

The case asks four things:

1. Build a scorecard: overall, by oncologist, by location.
2. Assess the new oncologist (Provider 1, hired Q1 2021) and the impact of two retirements (Provider 7 in late 2021, Provider 6 in early 2022).
3. Identify positive and negative trends in volume and payments.
4. Recommend follow-up analyses and additional data.

Management tracks four KPIs, two with targets:

| KPI | Target |
|---|---|
| Unique patients seen (and % with cancer) | No target |
| Total new patients (and % cancer) | 80 per quarter per oncologist |
| Total drug administrations (chemo vs non-chemo) | 400 chemo per quarter per oncologist |
| Payer mix (Commercial / Medicare / Medicaid) | Higher Commercial is better revenue |

---

## The data

One year of service-level records: **April 1, 2021 to March 31, 2022**. Four quarters. **47,989 rows**, one per service.

| Field | Notes |
|---|---|
| Date, Payment Amount, Payer | Payment stored as text ("$652.50 "), required parsing |
| Provider (1 to 8) | Case text says 6, data has 8. All 8 treated as oncologists |
| Clinic Location (1 to 4) | |
| Service Type / Subtype | Office visit, drug administration, lab |
| Patient Diagnosis, New Patient flag | 70.8% of patients have a cancer diagnosis |
| Referral Source | Populated only for the 2,545 new-patient rows |

---

## Approach

**Data preparation (Power Query).** Parsed `Payment Amount` from text to decimal, handling dollar signs, commas, trailing spaces, and one refund written in accounting format `(620.00)` as negative 620. Dropped redundant month and quarter columns. Kept patient IDs and CPT codes as text so they are never accidentally summed.

**Model (star schema).** A `CCC` fact table (grain: one service) surrounded by two dimensions: a `Date` table marked for time intelligence, and a hand-built `Provider` table carrying each oncologist's status (New, Established, Retired). Calendar quarters labeled Q2 2021 through Q1 2022, sorted so Q1 2022 lands last.

**Measures (DAX).** 30 measures covering the four KPIs, revenue, and target attainment. The targets are the subtle part. They are defined *per oncologist per quarter*, so a flat 80 or 400 is meaningless at the practice level. The scaled targets iterate each quarter and multiply by the oncologists actually active that quarter, which correctly uses 6 oncologists in Q1 2022 after the retirements, not 8.

**Design.** A custom light theme built from the OneOncology brand: emerald green, deep teal, slate ink on warm white. Serif headings, sans-serif numbers. Three pages sharing one layout skeleton for a consistent, product-grade feel.

---

## The dashboard

Three pages, each answering part of the brief.

### Page 1: Practice Scorecard
Overall health. Six KPI tiles, a quarter-by-quarter revenue and volume trend, payer mix by revenue, and two gauges tracking the practice against its new-patient and chemo targets.

### Page 2: Provider Performance
The per-oncologist scorecard. A conditional-formatted matrix grading every provider against target, plus two trend lines splitting volume by provider status to show the retirement cliff and the new hire's ramp in one glance.

### Page 3: Location & Payer Mix
The consolidation and reimbursement view. A location scorecard, payments concentration, payer mix by location, and revenue per patient by payer.

---

## Key findings

### 1. The practice is contracting on every axis

Revenue fell each quarter with no recovery.

| Quarter | Payments | Unique patients |
|---|---|---|
| Q2 2021 | $4.04M | 4,333 |
| Q3 2021 | $3.81M | 4,252 |
| Q4 2021 | $3.36M | 4,038 |
| Q1 2022 | $3.31M | 4,063 |

That is an 18% revenue decline in twelve months. Patient volume slid alongside it. This is the headline. Everything else explains it.

### 2. The retirements erased volume the new hire did not replace

Two oncologists left. Their output went to zero.

- **Provider 7** wound down through Q4 2021 and hit zero in Q1 2022.
- **Provider 6** worked a near-full Q4 2021, then zero in Q1 2022.

Together they were producing roughly 4,000 services a quarter at peak. **Provider 1**, the new hire, is ramping but has not closed the gap. Provider 1 sits at 88% of the new-patient target and 94% of the chemo target for the year. One new oncologist did not offset two departures. The math of the decline is right here.

### 3. Provider performance is wildly uneven

Against the 80 new-patients and 400-chemo per-quarter targets:

| Provider | Status | New patients | vs target | Chemo | vs target |
|---|---|---|---|---|---|
| Provider 1 | New | 281 | 88% | 1,498 | 94% |
| Provider 2 | Established | 352 | 110% | 1,700 | 106% |
| Provider 3 | Established | 332 | 104% | 1,874 | **117%** |
| Provider 4 | Established | 256 | **80%** | 1,170 | **73%** |
| Provider 5 | Established | **653** | **204%** | 1,420 | 89% |
| Provider 6 | Retired | 179 | 75% | 1,090 | 91% |
| Provider 7 | Retired | 212 | 88% | 1,128 | 94% |
| Provider 8 | Established | 280 | 88% | 914 | **57%** |

**Provider 5 is exceptional**, pulling more than double the new-patient target. **Provider 8 is the outlier down**, at 57% of the chemo target. **Provider 4 misses both.** The spread suggests capacity and scheduling differences worth investigating before hiring.

### 4. Payer mix is quietly draining margin

Commercial insurance pays the most. The practice is getting less of it.

- Revenue split: **Medicare 64%, Commercial 31%, Medicaid 5%.**
- Reimbursement per patient: **Commercial $2.2K, Medicare $1.6K, Medicaid $1.1K.**
- The trend: Medicare rose from 67% to 72% of patients across the year while Commercial fell.

Commercial pays nearly twice Medicaid for the same work. A mix drifting toward Medicare means the same volume earns less. This compounds the volume decline.

### 5. The consolidation call is not the obvious one

Payments concentrate heavily. Location 1 and Location 4 hold most of the revenue.

| Location | Payments | Patients | Revenue / patient | Medicare share |
|---|---|---|---|---|
| Location 1 | $7.3M | 4,400 | $1.7K | 63% |
| Location 4 | $3.9M | 2,568 | **$1.5K** | **78%** |
| Location 2 | $2.2M | 1,197 | $1.9K | 64% |
| Location 3 | **$1.2M** | 557 | **$2.1K** | 60% |

Location 3 looks like the easy cut. It is the smallest by revenue and volume. But it earns the **most per patient** ($2.1K) and carries the **best payer mix**. Location 4 is the opposite: high volume, lowest revenue per patient, and 78% Medicare. Closing Location 3 sheds the practice's highest-value patients. The real question is whether Location 3's patients can be absorbed by Location 1, and whether Location 4's payer contracts can be renegotiated.

---

## Recommendations

1. **Hire, and hire for capacity.** Two retirements removed more volume than one new oncologist can replace, and the decline confirms it. Provider 5 proves a single strong oncologist can carry double load. At least one additional hire is needed to return to pre-retirement volume.

2. **Do not close Location 3 reflexively.** It is small but high value. Model shifting its patients to Location 1 before cutting. Scrutinize Location 4 instead, where low reimbursement and heavy Medicare exposure are the real drag.

3. **Defend the payer mix.** Commercial patients are worth roughly twice Medicaid ones. Target referral sources and locations that bring Commercial volume. Treat the Medicare drift as a margin risk, not a neutral trend.

4. **Coach the underperformers.** Provider 4 and Provider 8 sit well below target. Before adding headcount, understand whether existing capacity is being used. The gap between Provider 5 and Provider 8 is a management opportunity, not just a hiring one.

---

## What I would analyze next

The case asks what further work would sharpen the decision. Revenue alone cannot answer a consolidation question. I would want:

- **Cost and expense data** per location and provider. Margin, not revenue, decides which site to keep. A high-revenue location can still lose money.
- **Provider FTE and scheduling data.** Are the underperformers part-time, or underutilized? This changes the hiring math.
- **Billed vs collected amounts and denials.** "Payment" here is paid amount. Collection rate by payer would confirm the reimbursement story.
- **Patient retention and churn** over a longer horizon. New-patient counts measure acquisition, not whether they stay.
- **Location capacity** (chairs, rooms, staff) to know whether Location 1 could absorb Location 3.
- **Local demographics and competition** around each site to assess consolidation risk.

---

## Tech stack

- **Power BI Desktop** for modeling, DAX, and visualization
- **Power Query (M)** for data cleaning
- **DAX** for 30 measures including filter-aware scaled targets
- **Custom JSON brand theme**
- **Python** (pandas-free, standard library) for data profiling and validation

Supporting files in this repo:
- `One Oncology Dashboard.pbix`: the Power BI report
- `CCC performance data.csv`: the source data, one row per service
- `One_Oncology_DAX_Measures.md`: the full measure specification
- `OneOncology-theme.json`: the Power BI theme
- `Driving Healthcare with Data.pdf`: the original 2024 case presentation

---

## Presentation outline (10 slides)

For the case discussion, this maps to a tight deck:

1. **Title** and the question: consolidate, hire, or both?
2. **The bottom line up front:** revenue down 18%, volume shrinking.
3. **Practice scorecard** (Page 1): KPIs and the trend.
4. **Targets:** 106% on new patients, 90% on chemo, but falling.
5. **The retirement cliff** (Page 2): two out, one ramping, gap unfilled.
6. **Provider scorecard:** the Provider 5 to Provider 8 spread.
7. **Payer mix erosion:** Commercial down, Medicare up, margin at risk.
8. **Location analysis** (Page 3): the Location 3 vs Location 4 paradox.
9. **Recommendations:** hire for capacity, rethink which site to cut, defend the mix.
10. **What I would analyze next:** cost data, FTEs, collections.
