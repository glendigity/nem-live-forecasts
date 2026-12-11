# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T13:40:00+11:00`
- **Published (Sydney):** `2026-12-11T13:32:30.364731+11:00` (**`+150s`** before interval start)
- **SHA-256 Digest:** `e8a1ee98f5fbeaec3134bceb79d11cd6d7d371f2b2536f6f16fa166026b5a89d`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1340.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 89.49 | **88.92** | 75.1 / 89.8 / 100.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 82.70 | **84.59** | 74.3 / 84.4 / 95.7 | +0.0 MW | +0.0 MW |
| **SA1** | 3.00 | **1.62** | -6.6 / 2.5 / 6.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -46.37 | **-64.64** | -115.2 / -57.1 / -35.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.35 | **-67.15** | -124.3 / -57.9 / -36.9 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `51`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$-2,848.65` vs AEMO Baseline `A$9,664.15` (**-12,512.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$-3,240.12` vs AEMO Baseline `A$9,221.96` (**-12,462.08**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$565.51` vs AEMO Baseline `A$599.25` (**-33.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$-253.23` (`342.9 MWh`) vs AEMO Baseline `A$1,534.00` (`254.5 MWh`) (**-1,787.22**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 3.49 | 3.59 | +3.1% |
| QLD1 | 7.86 | 5.80 | -26.2% |
| SA1 | 5.75 | 5.32 | -7.5% |
| TAS1 | 14.29 | 7.89 | -44.7% |
| VIC1 | 9.40 | 6.91 | -26.5% |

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
