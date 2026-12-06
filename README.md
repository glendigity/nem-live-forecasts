# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-06T22:15:00+11:00`
- **Published (Sydney):** `2026-12-06T22:07:12.218008+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `2c7397f33fa1cda5208f85e95d7170ff24e910b9fd6c423b367c1c47763d285f`
- **DigiCert Timestamp Proof:** `receipts/20261206/seal-20261206-2215.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 150.10 | **142.49** | 128.2 / 143.1 / 155.3 | +100.0 MW | +100.0 MW |
| **QLD1** | 127.70 | **131.96** | 119.5 / 132.5 / 143.3 | +100.0 MW | +0.0 MW |
| **SA1** | 87.03 | **89.74** | 66.6 / 86.9 / 122.8 | +0.0 MW | -0.0 MW |
| **TAS1** | 250.14 | **138.86** | 94.0 / 135.0 / 194.6 | +100.0 MW | +100.0 MW |
| **VIC1** | 388.78 | **167.19** | 122.2 / 159.0 / 234.3 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-06 22:06 AEDT`
- **Settled pre-outcome intervals:** `4`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$19,205.16` vs AEMO Baseline `A$12,729.36` (**+6,475.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$19,038.49` vs AEMO Baseline `A$12,621.02` (**+6,417.47**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 7.36 | 5.09 | -30.9% |
| QLD1 | 11.13 | 6.25 | -43.9% |
| SA1 | 10.61 | 11.33 | +6.8% |
| TAS1 | 70.67 | 31.26 | -55.8% |
| VIC1 | 75.62 | 36.85 | -51.3% |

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
