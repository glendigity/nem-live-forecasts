# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-06T23:40:00+11:00`
- **Published (Sydney):** `2026-12-06T23:32:16.073081+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `c08d577eb3fbc5dd1723c1d0013525d6ea85ff769c32574522ca9d395410fda9`
- **DigiCert Timestamp Proof:** `receipts/20261206/seal-20261206-2340.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.02 | **111.49** | 101.6 / 111.7 / 121.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 102.34 | **103.27** | 96.2 / 103.3 / 110.3 | +0.0 MW | +0.0 MW |
| **SA1** | 200.52 | **77.01** | 47.5 / 66.1 / 137.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -4.53 | **0.54** | -4.5 / -1.0 / 10.5 | -35.3 MW | +0.0 MW |
| **VIC1** | -6.10 | **-1.84** | -6.0 / -2.2 / 3.8 | +0.0 MW | +0.0 MW |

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
