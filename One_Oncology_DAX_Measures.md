# One Oncology Dashboard — DAX Measures

All measures live in the `CCC` table (fact). Time-intelligence and target measures also
reference the `Date` dimension. Grouped below by display folder.

_Consolidated & corrected build. 30 measures total._

**Changelog vs. the original 22:**
- 🔴 Fixed `Average Monthly Patients` — was averaging per **day**, now per **month**.
- 🟠 Removed duplicate `Patients with Cancer` (kept `Unique Patients with Cancer`).
- 🟡 Rewrote the 3 drug measures from `COUNTROWS(FILTER())` to the faster `CALCULATE()` form.
- ➕ Added: `Total Services`, `Total Visits`, `Total Labs`, `% Chemo of Admins`,
  `Active Oncologists`, scaled targets, and target-attainment measures.

---

## Patients

### Total Unique Patients
```dax
DISTINCTCOUNT('CCC'[Unique Patient ID])
```
Format: `0`

### Total Services
```dax
COUNTROWS('CCC')
```
Format: `#,0`

### Average Monthly Patients
```dax
AVERAGEX(
    VALUES('Date'[Month]),
    CALCULATE(DISTINCTCOUNT('CCC'[Unique Patient ID]))
)
```
Format: General number
> Fixed: iterates the `Date` table's month, not `Date of Service` (which gave a per-day average).

### Total New Patients
```dax
CALCULATE(
    DISTINCTCOUNT(CCC[Unique Patient ID]),
    CCC[New Patient Indicator] = "New Patient"
)
```
Format: `0`

---

## Cancer

### Unique Patients with Cancer
```dax
CALCULATE(
    DISTINCTCOUNT(CCC[Unique Patient ID]),
    CCC[Patient Diagnosis] = "Cancer"
)
```
Format: `0`
> The old `Patients with Cancer` measure (identical DAX) was removed as a duplicate.

### Percentage of Patients with Cancer
```dax
DIVIDE([Unique Patients with Cancer], [Total Unique Patients], 0)
```
Format: `0.00%`

### New Patients with Cancer
```dax
CALCULATE(
    DISTINCTCOUNT(CCC[Unique Patient ID]),
    CCC[New Patient Indicator] = "New Patient",
    CCC[Patient Diagnosis] = "Cancer"
)
```
Format: `0`

### Percentage of New Patients with Cancer
```dax
DIVIDE(
    [New Patients with Cancer],
    [Total New Patients],
    0
)
```
Format: `0.00%`

---

## Payer Mix

### Unique Patients - Commercial
```dax
CALCULATE(
    DISTINCTCOUNT(CCC[Unique Patient ID]),
    CCC[Payer] = "Commercial"
)
```
Format: `0`

### Percentage Unique Patients - Commercial
```dax
DIVIDE(
    [Unique Patients - Commercial],
    [Total Unique Patients],
    0
)
```
Format: `0.00%`

### Unique Patients - Medicare
```dax
CALCULATE(
    DISTINCTCOUNT(CCC[Unique Patient ID]),
    CCC[Payer] = "Medicare"
)
```
Format: `0`

### Percentage Unique Patients - Medicare
```dax
DIVIDE(
    [Unique Patients - Medicare],
    [Total Unique Patients],
    0
)
```
Format: `0.00%`

### Unique Patients - Medicaid
```dax
CALCULATE(
    DISTINCTCOUNT(CCC[Unique Patient ID]),
    CCC[Payer] = "Medicaid"
)
```
Format: `0`

### Percentage Unique Patients - Medicaid
```dax
DIVIDE(
    [Unique Patients - Medicaid],
    [Total Unique Patients],
    0
)
```
Format: `0.00%`
> Note: the three payer % measures can sum slightly above 100% because a patient may appear
> under more than one payer during the year. For a mix *chart* that sums to 100%, put `Payer`
> on the axis with `[Total Payments]` (revenue share) or `[Total Services]`.

---

## Financials

### Total Payments
```dax
SUM('CCC'[Payment Amount])
```
Format: `$#,0` (currency, en-US)

### Average Revenue
```dax
AVERAGE('CCC'[Payment Amount])
```
Format: `$#,0` (currency, en-US)
> Per-transaction average. Not to be confused with **Average Revenue Per Patient**.

### Average Revenue Per Patient
```dax
DIVIDE(
    SUM(CCC[Payment Amount]),
    DISTINCTCOUNT(CCC[Unique Patient ID]),
    0
)
```
Format: `$#,0` (currency, en-US)

---

## Service Volume

### Total Visits
```dax
CALCULATE(COUNTROWS(CCC), CCC[Service Type] = "Office Visit")
```
Format: `#,0`

### Total Labs
```dax
CALCULATE(COUNTROWS(CCC), CCC[Service Type] = "Laboratory and Pathology")
```
Format: `#,0`

---

## Drug Administrations

### Total Drug Administrations
```dax
CALCULATE(COUNTROWS(CCC), CCC[Service Type] = "Drug Administrations")
```
Format: `#,0`

### Chemo Drug Administrations
```dax
CALCULATE(COUNTROWS(CCC), CCC[Service Subtype] = "Chemotherapy Infusion")
```
Format: `#,0`

### Non-Chemo Drug Administrations
```dax
CALCULATE(COUNTROWS(CCC), CCC[Service Subtype] = "Non-Chemotherapy Infusion")
```
Format: `#,0`

### % Chemo of Admins
```dax
DIVIDE([Chemo Drug Administrations], [Total Drug Administrations], 0)
```
Format: `0.0%`

---

## Targets

### Target
```dax
80
```
Format: `0`
> Constant — use as a reference line in a **per-provider, per-quarter** visual only.

### Target for Chemo
```dax
400
```
Format: `0`
> Constant — use as a reference line in a **per-provider, per-quarter** visual only.

### Active Oncologists
```dax
DISTINCTCOUNT(CCC[Provider Name])
```
Format: `0`
> Counts oncologists with any activity in the current filter context (so Q1 2022 = 6, not 8).

### New Patient Target (Scaled)
```dax
SUMX(
    VALUES('Date'[Quarter No]),
    80 * CALCULATE(DISTINCTCOUNT(CCC[Provider Name]))
)
```
Format: `#,0`
> 80 new patients × active oncologists, summed per quarter. Self-adjusts to any time filter.

### Chemo Target (Scaled)
```dax
SUMX(
    VALUES('Date'[Quarter No]),
    400 * CALCULATE(DISTINCTCOUNT(CCC[Provider Name]))
)
```
Format: `#,0`
> 400 chemo admins × active oncologists, summed per quarter.

### New Patients vs Target %
```dax
DIVIDE([Total New Patients], [New Patient Target (Scaled)], 0)
```
Format: `0.0%`

### Chemo vs Target %
```dax
DIVIDE([Chemo Drug Administrations], [Chemo Target (Scaled)], 0)
```
Format: `0.0%`

---

## Verification (full year, no filters)

| Measure | Expected |
|---|---|
| Total Payments | $14,518,718 |
| Total Services | 47,989 |
| Total Unique Patients | 8,267 |
| Percentage of Patients with Cancer | 70.75% |
| Total New Patients | 2,545 |
| New Patient Target (Scaled) | 2,400 |
| New Patients vs Target % | 106.0% |
| Chemo Drug Administrations | 10,794 |
| Chemo Target (Scaled) | 12,000 |
| Chemo vs Target % | 90.0% |
| Total Drug Administrations | 19,028 |
| Non-Chemo Drug Administrations | 8,234 |
| Total Visits | 26,419 |
| Total Labs | 2,542 |
| Active Oncologists | 8 |
