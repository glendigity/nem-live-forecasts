# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T03:10:00+11:00`
- **Published (Sydney):** `2026-12-07T03:02:10.289987+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `8238cbf63a042e6cf83297a0a7feb8ee69a054b9413df532c2dde2bca8503453`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 100.89 | **96.17** | 88.2 / 96.6 / 102.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.83 | **94.58** | 89.0 / 94.8 / 99.3 | +0.0 MW | +0.0 MW |
| **SA1** | 22.01 | **22.44** | 15.2 / 23.0 / 27.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-4.15** | -7.6 / -5.4 / 3.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.10 | **-5.74** | -8.6 / -5.7 / -2.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 02:34 AEDT`
- **Settled pre-outcome intervals:** `58`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,390.51` vs AEMO Baseline `A$47,575.86` (**+5,814.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,892.32` vs AEMO Baseline `A$47,100.71` (**+5,791.61**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.04 | 4.41 | -51.2% |
| QLD1 | 5.52 | 3.92 | -29.0% |
| SA1 | 66.80 | 14.43 | -78.4% |
| TAS1 | 21.77 | 7.03 | -67.7% |
| VIC1 | 23.58 | 7.33 | -68.9% |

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
