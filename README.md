# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T17:30:00+11:00`
- **Published (Sydney):** `2026-12-11T17:22:55.167188+11:00` (**`+125s`** before interval start)
- **SHA-256 Digest:** `163e3f4517bcb3f20b78710ed39d320bde773fbb9bb656a5291f7810b95b0410`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1730.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 159.99 | **162.79** | 142.7 / 162.4 / 183.9 | +100.0 MW | +0.0 MW |
| **QLD1** | 147.84 | **158.33** | 139.6 / 157.5 / 179.5 | +0.0 MW | +0.0 MW |
| **SA1** | 270.00 | **259.64** | 178.4 / 260.5 / 336.8 | -100.0 MW | -100.0 MW |
| **TAS1** | 73.20 | **16.01** | -5.1 / 14.9 / 42.1 | +0.0 MW | +100.0 MW |
| **VIC1** | 73.62 | **22.16** | 2.0 / 21.2 / 46.4 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `99`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$40,165.00` vs AEMO Baseline `A$37,788.04` (**+2,376.96**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$39,042.08` vs AEMO Baseline `A$36,555.79` (**+2,486.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,823.75` vs AEMO Baseline `A$1,801.93` (**+21.82**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$28,443.11` (`707.1 MWh`) vs AEMO Baseline `A$16,544.72` (`634.2 MWh`) (**+11,898.39**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.31 | 9.14 | -19.2% |
| QLD1 | 15.99 | 11.04 | -30.9% |
| SA1 | 16.31 | 14.97 | -8.2% |
| TAS1 | 20.26 | 13.46 | -33.6% |
| VIC1 | 47.40 | 29.56 | -37.6% |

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
