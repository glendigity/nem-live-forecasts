# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T15:05:00+11:00`
- **Published (Sydney):** `2026-12-09T14:57:38.528636+11:00` (**`+142s`** before interval start)
- **SHA-256 Digest:** `31d7c85694e6522f90fc898b7576fcd4f69f6756785b4b6536e7e5a384646443`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1505.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 11.02 | **17.25** | 8.0 / 16.6 / 28.7 | +0.0 MW | -100.0 MW |
| **QLD1** | 19.86 | **45.81** | 18.5 / 39.5 / 93.6 | -100.0 MW | -100.0 MW |
| **SA1** | -178.00 | **-146.58** | -229.9 / -140.9 / -78.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -0.09 | **-0.17** | -5.1 / 0.1 / 3.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -64.55 | **-63.26** | -71.9 / -62.7 / -56.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `319`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$116,234.86` vs AEMO Baseline `A$95,990.99` (**+20,243.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$113,471.32` vs AEMO Baseline `A$93,644.66` (**+19,826.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,466.32` vs AEMO Baseline `A$2,831.46` (**-365.14**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$116,149.65` (`606.1 MWh`) vs AEMO Baseline `A$90,681.48` (`612.0 MWh`) (**+25,468.17**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.81 | 9.05 | -7.7% |
| QLD1 | 8.81 | 7.37 | -16.4% |
| SA1 | 14.85 | 10.85 | -26.9% |
| TAS1 | 13.71 | 10.02 | -26.9% |
| VIC1 | 14.31 | 10.03 | -29.9% |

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
