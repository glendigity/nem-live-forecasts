# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T11:35:00+11:00`
- **Published (Sydney):** `2026-12-15T11:27:09.851346+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `04dc7a303786884fafe2baf18f8d8f30b2bac4eec1f9a87cbd1d34fbeae37295`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-1135.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.52 | **105.70** | 91.2 / 106.3 / 118.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 90.05 | **92.35** | 82.9 / 92.1 / 102.8 | +0.0 MW | +0.0 MW |
| **SA1** | 154.13 | **148.16** | 114.9 / 150.9 / 173.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 15.06 | **59.49** | 27.5 / 53.3 / 108.1 | +100.0 MW | +0.0 MW |
| **VIC1** | 0.00 | **53.14** | 14.0 / 47.4 / 104.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1965` (`v3`: 825 · `v4`: 1140)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,049,393.46` vs AEMO Baseline `A$917,758.90` (**+131,634.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,034,609.17` vs AEMO Baseline `A$902,699.61` (**+131,909.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$23,751.22` vs AEMO Baseline `A$27,811.28` (**-4,060.07**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,055,858.21` (`457.6 MWh`) vs AEMO Baseline `A$908,981.65` (`255.6 MWh`) (**+146,876.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.83 | 11.55 | -31.4% |
| QLD1 | 13.92 | 10.34 | -25.7% |
| SA1 | 50.76 | 42.76 | -15.8% |
| TAS1 | 14.45 | 11.82 | -18.2% |
| VIC1 | 16.51 | 13.02 | -21.2% |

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
