# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T23:25:00+11:00`
- **Published (Sydney):** `2026-12-10T23:17:09.330732+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `f78aed09699a33ab7e40eee0fd8b6f480c689b8e1ed852405d69cefc449f5c7c`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-2325.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 210.00 | **191.53** | 159.1 / 192.7 / 221.5 | +0.0 MW | +100.0 MW |
| **QLD1** | 198.81 | **203.52** | 172.0 / 203.2 / 235.0 | +100.0 MW | +100.0 MW |
| **SA1** | 132.60 | **130.60** | 114.8 / 130.5 / 146.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.20 | **74.24** | 70.2 / 74.3 / 78.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 96.20 | **93.71** | 82.7 / 93.6 / 104.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `708`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$202,182.97` vs AEMO Baseline `A$172,018.63` (**+30,164.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$196,735.68` vs AEMO Baseline `A$167,319.40` (**+29,416.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,073.57` vs AEMO Baseline `A$6,717.33` (**-643.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$235,627.91` (`787.8 MWh`) vs AEMO Baseline `A$202,641.35` (`739.3 MWh`) (**+32,986.56**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.60 | 11.17 | -3.7% |
| QLD1 | 11.93 | 9.95 | -16.6% |
| SA1 | 27.07 | 17.34 | -35.9% |
| TAS1 | 12.21 | 9.70 | -20.6% |
| VIC1 | 13.62 | 10.76 | -21.0% |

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
