# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-06T23:15:00+11:00`
- **Published (Sydney):** `2026-12-06T23:07:11.458612+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `330cf14ce47808b3cd25f7746cbb0072b806b2193aabb1de808b942d1325511f`
- **DigiCert Timestamp Proof:** `receipts/20261206/seal-20261206-2315.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.65 | **127.23** | 117.8 / 126.7 / 138.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 108.69 | **113.33** | 105.1 / 113.0 / 122.8 | +0.0 MW | +0.0 MW |
| **SA1** | 273.46 | **140.19** | 54.7 / 122.5 / 273.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 1.07 | **2.54** | 0.3 / 1.9 / 7.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -0.00 | **1.21** | -1.6 / 0.9 / 5.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-06 23:04 AEDT`
- **Settled pre-outcome intervals:** `16`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,215.48` vs AEMO Baseline `A$44,712.81` (**+8,502.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,763.89` vs AEMO Baseline `A$44,335.16` (**+8,428.73**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.75 | 7.05 | -34.4% |
| QLD1 | 8.79 | 5.72 | -34.9% |
| SA1 | 49.77 | 14.28 | -71.3% |
| TAS1 | 66.24 | 17.36 | -73.8% |
| VIC1 | 78.48 | 21.66 | -72.4% |

---

## Independent Verification

Every 5-minute JSON receipt in `receipts/` is paired with a signed DigiCert RFC-3161 `.tsr` proof. Verify any interval offline:
```bash
openssl ts -reply -in receipts/YYYYMMDD/seal-YYYYMMDD-HHMM.tsr -text | grep -E 'Time stamp|Message data'
```

## Methodology

- **Public data only:** Uses strictly pre-gate-closure NEMWEB public feeds (`DispatchIS`, `DispatchSCADA`, `P5MIN`, `PredispatchIS`; unit-confidential constraint rows excluded).
- **Apples-to-apples benchmark:** Both strategies control an identical `100 MW / 200 MWh` battery (85% round-trip efficiency, `A$10/MWh` discharge wear, `A$1/MWh` slippage) with zero manual overrides.
- **Automated settlement:** Settled every 30 minutes against official `DispatchIS` actuals. Only strictly pre-outcome intervals count toward the scorecard.

## 30-Day Shadow-Mode Pilots

Interested in benchmarking **NEM PricePredict** against your incumbent autobidder on your own BESS or VPP asset specs? Email **glen.maisey@gmail.com**.
