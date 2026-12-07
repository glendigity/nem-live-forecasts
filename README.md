# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T15:55:00+11:00`
- **Published (Sydney):** `2026-12-07T15:47:09.574903+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `782dc8e00c5130c730cbb65c37babaf4a6b002a1abc2b6f1c0aa69dd630fca75`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1555.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.56 | **113.84** | 93.6 / 113.0 / 137.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 88.60 | **97.14** | 81.1 / 96.9 / 114.1 | -100.0 MW | -100.0 MW |
| **SA1** | -101.02 | **-116.86** | -145.4 / -112.7 / -100.9 | +100.0 MW | +100.0 MW |
| **TAS1** | -14.82 | **-23.05** | -41.2 / -20.8 / -11.1 | -100.0 MW | -100.0 MW |
| **VIC1** | -44.23 | **-41.09** | -57.0 / -39.9 / -29.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 15:34 AEDT`
- **Settled pre-outcome intervals:** `129`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,599.83` vs AEMO Baseline `A$51,257.46` (**+2,342.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,608.12` vs AEMO Baseline `A$50,071.03` (**+2,537.10**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$40,125.03` (`591.6 MWh`) vs AEMO Baseline `A$38,362.88` (`522.0 MWh`) (**+1,762.14**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.65 | 6.45 | -39.5% |
| QLD1 | 7.87 | 6.21 | -21.1% |
| SA1 | 51.34 | 15.15 | -70.5% |
| TAS1 | 13.46 | 6.73 | -50.0% |
| VIC1 | 12.49 | 4.89 | -60.9% |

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
