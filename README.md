[RCAD_README.md](https://github.com/user-attachments/files/26123677/RCAD_README.md)
# RCAD Operations Management Analysis
**Course:** Operations Management (ESMA351) — Khalifa University, Fall 2025  
**Client:** Reem Clinic Abu Dhabi (RCAD)  
**Tools:** Python (pandas, numpy, matplotlib) · Minitab · Operations Research methods  

---

## Overview
End-to-end operations analysis of a 150-patient/day outpatient clinic, covering three issues:

1. **Patient flow & bottleneck analysis** — process capacity, utilization, and waiting time
2. **Inventory optimization** — EOQ model to replace an outdated 6-week ordering policy
3. **Demand forecasting** — regression and seasonal indices to predict ICU admissions

---

## Files

| File | Contents |
|------|----------|
| `issue1_patient_flow_bottleneck.ipynb` | Capacity calculations, bottleneck identification, value-added analysis, charts |
| `issue2_eoq_inventory.ipynb` | EOQ model, cost comparison vs current policy, total cost curve |
| `issue3_icu_forecasting.ipynb` | Seasonal indices, regression summary, Jan–Mar forecasts, staffing implications |
| `RCAD_Minitab.mpx` | Minitab workfile — Issue 3 regression output and residual diagnostics |
| `OM_Project.pdf` | Full written report |
| `RCAD_Case_Study_PPT.pdf` | Presentation slides |

---

## Issue 1 — Patient Flow & Bottleneck

**6-stage patient flow:** Security → Registration → Vitals → Doctor → Coordinator → Pharmacy

| Stage | Staff | Capacity (pts/hr) | Utilization |
|-------|-------|-------------------|-------------|
| Security | 1 | 30.0 | 71% |
| Registration | 4 | 30.0 | 71% |
| Vitals | 7 | 70.0 | 31% |
| Physicians | 9 | 27.0 | 79% |
| Coordinators | 3 | 25.7 | 83% |
| **Pharmacy** ⚠️ | **2** | **10.9** | **196%** |

**Bottleneck: Pharmacy** — operating at up to 196% of required capacity.  
Average patient spends **166 minutes** in the clinic, of which **112 minutes (67%) is waiting**.

### Top Recommendations
- Add a 3rd pharmacy technician during peak hours
- Enable e-prescriptions so pharmacy starts filling before patient arrives
- Pre-registration / online check-in to reduce front-end waiting

---

## Issue 2 — EOQ Inventory Optimization

| Metric | 6-Week Policy | EOQ Policy |
|--------|--------------|------------|
| Order quantity | 6,000 packages | 2,828 packages |
| Cycle length | 6.0 weeks | 2.83 weeks |
| Annual total cost | ~$29,640 | **$11,770** |
| **Annual savings** | — | **~$17,870 (−60%)** |

The clinic was holding more than twice the optimal inventory, paying unnecessary holding costs.

---

## Issue 3 — ICU Admissions Forecasting

**Regression model:** Admissions = β₀ + β_Month + β_Day + error  
**R² ≈ 0.78** — month explains ~78% of variation; day-of-week effect is weaker (p = 0.325)

| Month | Mean Admissions | Monthly Index |
|-------|----------------|---------------|
| January | 40.3 | −15.6 (quiet) |
| July | 71.3 | +15.4 (peak) |
| December | 63.3 | +7.4 |

**Jan–Mar forecasts:**

| Day | January | February | March |
|-----|---------|----------|-------|
| Sunday | 38.0 | 43.4 | 50.3 |
| Thursday | 42.6 | 48.1 | 54.9 |

Admissions increase steadily from January through summer; Thursday is consistently the busiest day of the week.

---

## How to Run

All notebooks use standard Python libraries only:

```bash
pip install pandas numpy matplotlib
```

Open any `.ipynb` file in Jupyter and run all cells. No special solvers or licensed software required.  
For the full regression diagnostics, open `RCAD_Minitab.mpx` in Minitab.
