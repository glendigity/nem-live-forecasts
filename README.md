# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-16T20:15:00+11:00`
- **Published (Sydney):** `2026-12-16T20:07:12.891309+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `3287fe7cddcfb4ebe89f2cd110480741e30ff487b8c4610bdadd82f0bc0312ed`
- **DigiCert Timestamp Proof:** `receipts/20261216/seal-20261216-2015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 143.00 | **142.82** | 131.0 / 142.4 / 156.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 142.69 | **157.15** | 144.0 / 155.8 / 174.2 | +0.0 MW | +0.0 MW |
| **SA1** | 205.01 | **209.51** | 189.2 / 207.8 / 235.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 153.69 | **149.69** | 133.6 / 150.1 / 164.6 | +100.0 MW | +0.0 MW |
| **VIC1** | 172.45 | **171.50** | 156.6 / 170.8 / 188.7 | +0.0 MW | +0.0 MW |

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
