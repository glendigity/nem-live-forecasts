# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T18:20:00+11:00`
- **Published (Sydney):** `2026-12-14T18:12:10.544617+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `4733b700e4c5b90b7ae2eb607d07a1653cf8f339181ff2c0f28d08d2dca702ff`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1820.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.88 | **142.91** | 130.3 / 142.5 / 157.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 125.80 | **141.79** | 128.3 / 140.5 / 159.2 | +0.0 MW | +0.0 MW |
| **SA1** | 120.44 | **120.31** | 96.7 / 121.2 / 140.9 | -100.0 MW | -100.0 MW |
| **TAS1** | 125.14 | **129.76** | 106.0 / 130.8 / 150.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 136.64 | **143.12** | 117.8 / 143.2 / 167.6 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1769` (`v3`: 825 · `v4`: 944)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$617,412.55` vs AEMO Baseline `A$448,446.87` (**+168,965.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$603,648.08` vs AEMO Baseline `A$434,732.58` (**+168,915.50**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,811.83` vs AEMO Baseline `A$22,635.50` (**-1,823.67**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$646,770.06` (`677.5 MWh`) vs AEMO Baseline `A$489,160.20` (`727.9 MWh`) (**+157,609.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.80 | 12.09 | -32.1% |
| QLD1 | 14.97 | 10.94 | -26.9% |
| SA1 | 26.95 | 19.10 | -29.1% |
| TAS1 | 14.90 | 11.99 | -19.5% |
| VIC1 | 17.02 | 13.27 | -22.0% |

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
