# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T03:40:00+11:00`
- **Published (Sydney):** `2026-12-11T03:32:10.249365+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `9facd397c557141919d5b37a232cb5d269032753f1911ef4e323e6005f6090a6`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0340.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 155.84 | **150.79** | 134.7 / 151.4 / 165.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 139.50 | **144.75** | 131.3 / 144.3 / 159.2 | +0.0 MW | -100.0 MW |
| **SA1** | 119.57 | **118.54** | 105.8 / 118.5 / 131.0 | +100.0 MW | +0.0 MW |
| **TAS1** | 103.91 | **101.60** | 86.7 / 102.5 / 113.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 112.82 | **109.86** | 94.1 / 110.5 / 123.3 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `762`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$253,335.34` vs AEMO Baseline `A$199,080.29` (**+54,255.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$247,462.00` vs AEMO Baseline `A$194,206.06` (**+53,255.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,311.52` vs AEMO Baseline `A$6,992.31` (**-680.79**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$233,372.12` (`359.1 MWh`) vs AEMO Baseline `A$205,173.16` (`549.5 MWh`) (**+28,198.96**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.76 | 11.33 | -3.7% |
| QLD1 | 12.17 | 10.20 | -16.2% |
| SA1 | 26.05 | 16.71 | -35.8% |
| TAS1 | 11.93 | 9.54 | -20.0% |
| VIC1 | 13.37 | 10.58 | -20.9% |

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
