# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T02:30:00+11:00`
- **Published (Sydney):** `2026-12-07T02:22:08.881476+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `d6134451e169b32c4f62ee2f673e71af3ff26d4f8e9597fdd387e72ce8893444`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0230.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.44 | **104.05** | 96.6 / 104.7 / 109.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 99.62 | **102.21** | 96.4 / 102.5 / 107.1 | +0.0 MW | +0.0 MW |
| **SA1** | 29.60 | **22.66** | 14.8 / 22.6 / 30.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -8.48 | **-6.80** | -8.9 / -7.4 / -2.4 | -100.0 MW | -100.0 MW |
| **VIC1** | -8.06 | **-6.87** | -9.4 / -6.9 / -4.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 02:04 AEDT`
- **Settled pre-outcome intervals:** `52`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,268.68` vs AEMO Baseline `A$47,271.27` (**+5,997.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,787.15` vs AEMO Baseline `A$46,837.80` (**+5,949.36**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.35 | 4.71 | -49.6% |
| QLD1 | 5.63 | 4.15 | -26.4% |
| SA1 | 70.67 | 14.49 | -79.5% |
| TAS1 | 23.21 | 7.64 | -67.1% |
| VIC1 | 26.15 | 8.12 | -69.0% |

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
