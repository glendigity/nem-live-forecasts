# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T16:25:00+11:00`
- **Published (Sydney):** `2026-12-10T16:17:09.395862+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `9aa8b52e5c4814df84640fdb6a2d04b442f639da6bb1cfd4dc47178271a9ac1a`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1625.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 81.77 | **71.58** | 42.8 / 73.2 / 96.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.51 | **70.73** | 38.2 / 71.5 / 102.7 | -100.0 MW | +0.0 MW |
| **SA1** | 0.88 | **0.40** | -8.9 / 1.2 / 6.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -157.83 | **-40.06** | -115.0 / -31.8 / 7.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -245.68 | **-73.97** | -136.8 / -68.8 / -32.3 | +0.0 MW | +0.0 MW |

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
