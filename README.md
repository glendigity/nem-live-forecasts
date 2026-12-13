# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T15:40:00+11:00`
- **Published (Sydney):** `2026-12-13T15:32:08.881529+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `67707f65a00376169d265370cb88981846f5327830bc8c91c7844cab98fe50ca`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1540.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 83.16 | **86.45** | 74.9 / 86.2 / 99.4 | -100.0 MW | +0.0 MW |
| **QLD1** | 70.75 | **74.90** | 65.2 / 74.1 / 87.7 | +0.0 MW | -100.0 MW |
| **SA1** | 30.02 | **88.73** | 38.4 / 87.4 / 140.9 | +0.0 MW | -100.0 MW |
| **TAS1** | 30.05 | **61.48** | 31.2 / 62.6 / 88.9 | -100.0 MW | -100.0 MW |
| **VIC1** | 15.00 | **51.47** | 18.7 / 52.6 / 80.4 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1457` (`v3`: 825 · `v4`: 632)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$559,155.73` vs AEMO Baseline `A$453,506.34` (**+105,649.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$547,864.89` vs AEMO Baseline `A$442,858.47` (**+105,006.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$16,202.41` vs AEMO Baseline `A$17,879.62` (**-1,677.21**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$555,387.64` (`403.1 MWh`) vs AEMO Baseline `A$433,985.82` (`231.4 MWh`) (**+121,401.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.72 | 11.29 | -17.8% |
| QLD1 | 14.55 | 10.93 | -24.9% |
| SA1 | 28.54 | 19.90 | -30.3% |
| TAS1 | 14.01 | 12.15 | -13.2% |
| VIC1 | 17.58 | 13.95 | -20.7% |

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
