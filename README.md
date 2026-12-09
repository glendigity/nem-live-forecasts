# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T12:25:00+11:00`
- **Published (Sydney):** `2026-12-09T12:17:20.594639+11:00` (**`+160s`** before interval start)
- **SHA-256 Digest:** `d5759de81798a1a52dc45a8141b15898182f5d45dc1e1920f996aca18b39f345`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1225.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 25.07 | **29.30** | 22.1 / 29.2 / 37.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 22.87 | **24.46** | 19.6 / 24.1 / 30.5 | +0.0 MW | +0.0 MW |
| **SA1** | -94.00 | **-51.40** | -92.4 / -48.8 / -17.6 | +0.0 MW | -100.0 MW |
| **TAS1** | 0.08 | **0.73** | -3.5 / 0.9 / 4.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.35 | **-42.40** | -50.1 / -41.9 / -36.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `289`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$88,283.11` vs AEMO Baseline `A$66,248.62` (**+22,034.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$85,922.78` vs AEMO Baseline `A$64,235.82` (**+21,686.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,329.95` vs AEMO Baseline `A$2,684.69` (**-354.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$86,216.64` (`267.8 MWh`) vs AEMO Baseline `A$64,298.59` (`371.4 MWh`) (**+21,918.05**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.37 | 9.20 | -11.2% |
| QLD1 | 8.34 | 6.98 | -16.3% |
| SA1 | 10.15 | 7.46 | -26.5% |
| TAS1 | 15.09 | 10.97 | -27.3% |
| VIC1 | 15.18 | 10.50 | -30.8% |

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
