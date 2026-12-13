# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T16:40:00+11:00`
- **Published (Sydney):** `2026-12-13T16:32:12.107835+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `ed3e5176bf3957d8f471e8804710d5d7b1b62fddd7aa222e894fd20ce78ad06f`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1640.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 119.75 | **123.56** | 109.3 / 123.3 / 139.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.23 | **101.62** | 88.7 / 100.6 / 118.0 | +0.0 MW | +0.0 MW |
| **SA1** | 120.44 | **137.98** | 112.7 / 133.8 / 178.5 | +0.0 MW | -100.0 MW |
| **TAS1** | 103.20 | **105.78** | 90.6 / 105.6 / 121.8 | +100.0 MW | +0.0 MW |
| **VIC1** | 112.43 | **114.80** | 101.3 / 114.7 / 128.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1475` (`v3`: 825 · `v4`: 650)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$544,306.41` vs AEMO Baseline `A$439,374.02` (**+104,932.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$532,723.90` vs AEMO Baseline `A$428,426.14` (**+104,297.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$16,484.92` vs AEMO Baseline `A$18,177.61` (**-1,692.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$569,186.80` (`655.3 MWh`) vs AEMO Baseline `A$442,127.29` (`474.5 MWh`) (**+127,059.51**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.69 | 11.25 | -17.8% |
| QLD1 | 14.55 | 10.93 | -24.9% |
| SA1 | 28.83 | 20.12 | -30.2% |
| TAS1 | 14.12 | 12.20 | -13.6% |
| VIC1 | 17.65 | 13.97 | -20.8% |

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
