# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-16T20:40:00+11:00`
- **Published (Sydney):** `2026-12-16T20:32:21.028828+11:00` (**`+159s`** before interval start)
- **SHA-256 Digest:** `cb35001b4e2edbbb9882ee17b53243cd9374a4ba1dec2531a2cbb9c7f1f7976b`
- **DigiCert Timestamp Proof:** `receipts/20261216/seal-20261216-2040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 140.29 | **140.13** | 131.4 / 139.8 / 149.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 138.20 | **149.53** | 140.2 / 148.6 / 161.7 | +0.0 MW | +0.0 MW |
| **SA1** | 205.06 | **214.67** | 196.2 / 212.7 / 239.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 145.75 | **147.63** | 134.0 / 147.5 / 161.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 164.14 | **168.27** | 156.0 / 167.2 / 184.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-16 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2035` (`v3`: 825 · `v4`: 1210)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,075,065.58` vs AEMO Baseline `A$903,759.79` (**+171,305.79**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,059,559.02` vs AEMO Baseline `A$888,098.42` (**+171,460.60**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$24,249.47` vs AEMO Baseline `A$28,474.17` (**-4,224.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,084,294.55` (`543.3 MWh`) vs AEMO Baseline `A$896,753.79` (`421.9 MWh`) (**+187,540.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.53 | 11.46 | -30.7% |
| QLD1 | 14.10 | 10.32 | -26.8% |
| SA1 | 49.67 | 41.90 | -15.6% |
| TAS1 | 14.78 | 12.10 | -18.2% |
| VIC1 | 16.74 | 13.17 | -21.4% |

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
