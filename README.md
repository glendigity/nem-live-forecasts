# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T09:50:00+11:00`
- **Published (Sydney):** `2026-12-17T09:42:41.174020+11:00` (**`+139s`** before interval start)
- **SHA-256 Digest:** `540cc35cac6be98b972dccba5cc32e259e440a3b7d7472e6a0ae7ac8284fbbd4`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0950.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 102.68 | **103.47** | 90.4 / 103.6 / 116.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.09 | **94.62** | 83.2 / 94.4 / 106.8 | +0.0 MW | +0.0 MW |
| **SA1** | 25.83 | **27.48** | 15.2 / 27.7 / 38.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-7.84** | -11.6 / -7.9 / -3.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -19.99 | **-16.73** | -22.3 / -16.9 / -10.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2193` (`v3`: 825 · `v4`: 1368)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,124,898.42` vs AEMO Baseline `A$932,857.07` (**+192,041.35**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,108,571.22` vs AEMO Baseline `A$916,011.72` (**+192,559.50**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$27,299.74` vs AEMO Baseline `A$32,093.77` (**-4,794.03**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,116,885.34` (`288.6 MWh`) vs AEMO Baseline `A$918,274.72` (`258.1 MWh`) (**+198,610.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.07 | 11.13 | -30.8% |
| QLD1 | 13.56 | 10.00 | -26.3% |
| SA1 | 47.27 | 39.90 | -15.6% |
| TAS1 | 14.69 | 12.30 | -16.3% |
| VIC1 | 16.54 | 13.28 | -19.7% |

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
