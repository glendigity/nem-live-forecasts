# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T12:25:00+11:00`
- **Published (Sydney):** `2026-12-08T12:22:07.529871+11:00` (**`+-127s`** before interval start)
- **SHA-256 Digest:** `18ca42efbfcd58aa81a918e2b70cce876007504fbdbface611dc2d018ac2a7dc`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1225.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.21 | **15.81** | 3.3 / 16.7 / 25.7 | +0.0 MW | +100.0 MW |
| **QLD1** | -1.06 | **0.53** | -3.3 / 0.3 / 5.3 | +0.0 MW | +0.0 MW |
| **SA1** | -71.63 | **-10.88** | -53.3 / -5.8 / 16.6 | +100.0 MW | -100.0 MW |
| **TAS1** | -7.31 | **-7.65** | -12.9 / -7.8 / -1.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -33.03 | **-14.42** | -31.8 / -14.8 / 4.2 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `24`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$6,551.23` vs AEMO Baseline `A$4,369.43` (**+2,181.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$6,221.34` vs AEMO Baseline `A$3,936.28` (**+2,285.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$99.22` vs AEMO Baseline `A$97.35` (**+1.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$6,320.56` (`282.1 MWh`) vs AEMO Baseline `A$4,033.62` (`410.3 MWh`) (**+2,286.94**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.85 | 12.27 | -4.5% |
| QLD1 | 7.72 | 5.99 | -22.4% |
| SA1 | 7.07 | 4.07 | -42.4% |
| TAS1 | 40.97 | 11.64 | -71.6% |
| VIC1 | 10.15 | 3.52 | -65.3% |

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
