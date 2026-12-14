# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T08:30:00+11:00`
- **Published (Sydney):** `2026-12-15T08:22:53.703291+11:00` (**`+127s`** before interval start)
- **SHA-256 Digest:** `3f9385564b89e039b301ed84828c467b0969b0d24a7fba28cfe6afb570526fac`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0830.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.49 | **108.77** | 94.5 / 108.8 / 123.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 82.13 | **84.97** | 74.3 / 84.8 / 96.3 | -100.0 MW | +0.0 MW |
| **SA1** | 0.00 | **15.25** | -3.4 / 10.9 / 47.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 38.07 | **12.43** | -9.7 / 12.1 / 37.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 35.85 | **11.49** | -8.7 / 10.5 / 35.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1930` (`v3`: 825 · `v4`: 1105)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,050,004.26` vs AEMO Baseline `A$898,345.51` (**+151,658.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,035,601.03` vs AEMO Baseline `A$883,687.47` (**+151,913.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$23,434.07` vs AEMO Baseline `A$25,478.88` (**-2,044.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,041,193.42` (`285.7 MWh`) vs AEMO Baseline `A$881,688.54` (`205.9 MWh`) (**+159,504.88**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.07 | 11.66 | -31.7% |
| QLD1 | 14.13 | 10.47 | -25.9% |
| SA1 | 50.65 | 42.54 | -16.0% |
| TAS1 | 14.27 | 11.66 | -18.3% |
| VIC1 | 16.38 | 12.87 | -21.4% |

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
