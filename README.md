# plantiq
# PlantIQ V1: SAP OT-to-FI Production Variance Command Center

![PlantIQ V1 Dashboard](dashboard/plantiq_dashboard.png)

## Executive Overview
PlantIQ V1 bridges shop-floor Operational Technology (OT) material movements (`COOIS`) with SAP FI/CO standard valuation (`MBEW`) and profitability (`CO-PA`). The Python ETL pipeline (`plantiq_etl.py`) cleanses European SAP numeric strings (`1.250,00-`), strips UTF-8 BOM header artifacts, deduplicates plant split-valuations under `validate="many_to_one"`, and feeds an interactive Power BI command center (`PlantIQ_V1.pbix`).

## Forensic Reconciliation Summary (Plant 1010)
| SAP Movement Type | Meaning / Polarity | Rows | Actual Cost (EUR) | Std Expected Cost (EUR) | Total Variance (EUR) |
| :--- | :--- | :---: | ---: | ---: | ---: |
| **261** | Component Issues (+ Debit) | 121 | +515,529.48 | +516,520.51 | -991.03 |
| **101** | Finished-Goods Receipts (- Credit) | 36 | -526,710.46 | -545,112.83 | +18,402.37 |
| **102** | Receipt Reversal (+ Debit) | 1 | +4,311.39 | +4,461.65 | -150.26 |
| **Total** | **Net Unabsorbed / Valuation Balance** | **158** | **-6,869.59** | **-24,130.67** | **+17,261.08** |

## V1 → V1.1 UoM Grain Remediation (`T-FL3C00`)
* **Root Cause Caught:** Multiplying SAP's Unit of Entry (`qty_in_uoe_+_sign`) against `MBEW` standard costs (which are strictly denominated in SAP's Base Unit of Measure, `MEINS`) inflated expected costs on `T-FL3C00` by a **`700:1`** ratio (`5,600` entry units vs. `8` base units on Orders `1000041`/`1000050`), generating a phantom `-4.61M EUR` portfolio anomaly (`-1,268,480.00 EUR` per order).
* **Governance Fix:** Rather than hardcoding an arbitrary `/ 1000` divisor in Python, Step 7 was aligned to SAP's native audited Base Unit column (`qty_in_base_un._+_sign`), correcting Order `1000041` to its true **`-214.40 EUR`** variance (`1,600.00 - 1,814.40`) while retaining `uom_conversion_ratio` and `uom_mismatch_flag` across all **`9`** affected rows for operational review.

---
*Disclaimer: All figures, material IDs, and order numbers are derived from synthetic SAP S/4HANA Global Bike (Company Code / Plant `1010`) training sandbox exports.*

