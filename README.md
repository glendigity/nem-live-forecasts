# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T16:30:00+11:00`
- **Published (Sydney):** `2026-12-10T16:22:33.534355+11:00` (**`+147s`** before interval start)
- **SHA-256 Digest:** `89416e2a5fb39f5d782fcb7445b4b910a29ebad7cc81a5bda80e28b9551ca489`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1630.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 64.02 | **71.50** | 58.2 / 70.6 / 87.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 64.29 | **79.41** | 62.6 / 76.4 / 106.4 | +0.0 MW | -100.0 MW |
| **SA1** | -4.22 | **-2.87** | -10.0 / -2.8 / 3.8 | -100.0 MW | +0.0 MW |
| **TAS1** | -61.66 | **-44.98** | -76.4 / -44.6 / -14.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -58.42 | **-57.59** | -72.3 / -56.9 / -45.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `624`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$178,791.99` vs AEMO Baseline `A$165,688.08` (**+13,103.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$173,930.98` vs AEMO Baseline `A$161,523.66` (**+12,407.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$4,864.80` vs AEMO Baseline `A$5,414.29` (**-549.49**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$190,300.06` (`748.9 MWh`) vs AEMO Baseline `A$174,394.28` (`697.7 MWh`) (**+15,905.77**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.91 | 10.34 | -5.3% |
| QLD1 | 10.48 | 8.64 | -17.5% |
| SA1 | 27.68 | 17.37 | -37.3% |
| TAS1 | 11.93 | 9.25 | -22.4% |
| VIC1 | 12.17 | 10.13 | -16.7% |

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
