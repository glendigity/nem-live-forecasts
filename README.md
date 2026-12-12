# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T08:10:00+11:00`
- **Published (Sydney):** `2026-12-13T08:02:09.064336+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `995e6b4691868a3dc164c650590882957d6161871814cbf44d29671c5aa4baa0`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0810.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.67 | **66.79** | 57.0 / 67.0 / 75.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 58.18 | **59.48** | 51.4 / 59.4 / 67.8 | +0.0 MW | +0.0 MW |
| **SA1** | 64.39 | **60.87** | 38.0 / 62.1 / 80.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 70.99 | **69.81** | 58.4 / 70.6 / 78.4 | +0.0 MW | +100.0 MW |
| **VIC1** | 64.30 | **60.38** | 44.9 / 61.4 / 72.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1373` (`v3`: 825 · `v4`: 548)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$581,636.91` vs AEMO Baseline `A$465,426.98` (**+116,209.93**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$570,864.82` vs AEMO Baseline `A$455,194.63` (**+115,670.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$15,002.21` vs AEMO Baseline `A$16,490.49` (**-1,488.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$558,536.99` (`46.1 MWh`) vs AEMO Baseline `A$447,505.02` (`96.8 MWh`) (**+111,031.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.10 | 11.58 | -17.9% |
| QLD1 | 14.80 | 11.10 | -25.0% |
| SA1 | 27.73 | 20.00 | -27.9% |
| TAS1 | 14.24 | 12.22 | -14.2% |
| VIC1 | 18.08 | 14.25 | -21.2% |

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
