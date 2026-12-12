# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T22:25:00+11:00`
- **Published (Sydney):** `2026-12-12T22:17:11.513734+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `59296f43f481f9cce017710bb46181115cf9bcf9c590e22c718a80669d1e6a58`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-2225.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 294.90 | **282.80** | 250.2 / 282.4 / 316.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 265.00 | **277.38** | 247.9 / 275.7 / 311.0 | +0.0 MW | +0.0 MW |
| **SA1** | 257.84 | **269.60** | 241.8 / 267.6 / 303.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 232.65 | **192.50** | 143.8 / 193.8 / 238.2 | +0.0 MW | +80.0 MW |
| **VIC1** | 270.05 | **268.85** | 241.0 / 268.1 / 298.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1256` (`v3`: 825 · `v4`: 431)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$487,926.69` vs AEMO Baseline `A$405,831.41` (**+82,095.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$477,798.16` vs AEMO Baseline `A$396,205.01` (**+81,593.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$12,442.78` vs AEMO Baseline `A$13,936.60` (**-1,493.83**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$490,915.66` (`493.3 MWh`) vs AEMO Baseline `A$382,409.28` (`369.5 MWh`) (**+108,506.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.67 | 11.57 | -15.4% |
| QLD1 | 14.60 | 11.05 | -24.3% |
| SA1 | 28.87 | 20.73 | -28.2% |
| TAS1 | 14.37 | 12.07 | -16.0% |
| VIC1 | 18.43 | 14.52 | -21.2% |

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
