# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-06T23:25:00+11:00`
- **Published (Sydney):** `2026-12-06T23:17:11.541787+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `9d95693908f10a9826b4e9820d9d5cff30d0c59055c7e4cfcad04991cdc1ea4f`
- **DigiCert Timestamp Proof:** `receipts/20261206/seal-20261206-2325.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.65 | **125.34** | 116.3 / 125.5 / 134.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 111.01 | **113.27** | 106.0 / 113.4 / 120.3 | +0.0 MW | +0.0 MW |
| **SA1** | 622.70 | **104.96** | 58.7 / 86.9 / 209.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-0.12** | -6.5 / -1.5 / 10.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -9.64 | **-0.71** | -7.9 / -1.2 / 8.1 | +0.0 MW | -100.0 MW |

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
