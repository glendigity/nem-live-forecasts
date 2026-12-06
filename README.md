# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T01:25:00+11:00`
- **Published (Sydney):** `2026-12-07T01:17:08.141286+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `a35ac74b947b2801b4d31d4a081cdc15aafd82038ed62a2e6fd83dae1cc5f3ed`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.02 | **107.81** | 98.1 / 108.5 / 115.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 110.46 | **108.13** | 101.1 / 108.4 / 114.4 | +0.0 MW | +0.0 MW |
| **SA1** | 58.28 | **46.69** | 30.4 / 47.0 / 62.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **0.27** | -7.7 / -1.9 / 14.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.10 | **-3.34** | -6.8 / -3.7 / 1.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 01:04 AEDT`
- **Settled pre-outcome intervals:** `40`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,259.49` vs AEMO Baseline `A$47,271.27` (**+5,988.22**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,779.44` vs AEMO Baseline `A$46,837.80` (**+5,941.64**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.80 | 4.96 | -49.4% |
| QLD1 | 5.79 | 4.24 | -26.8% |
| SA1 | 84.36 | 17.26 | -79.5% |
| TAS1 | 29.03 | 8.90 | -69.4% |
| VIC1 | 33.15 | 9.88 | -70.2% |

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
