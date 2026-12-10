# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T01:25:00+11:00`
- **Published (Sydney):** `2026-12-11T01:17:09.351492+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `2957e41b7d881424d64596f94687f2937a55a56d972dac8d8eac48b8c4c324c1`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.89 | **161.99** | 148.7 / 162.3 / 174.9 | +100.0 MW | +0.0 MW |
| **QLD1** | 144.00 | **151.54** | 141.3 / 151.0 / 163.3 | +100.0 MW | +0.0 MW |
| **SA1** | 105.67 | **114.39** | 103.5 / 113.1 / 129.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.69 | **77.17** | 71.0 / 76.5 / 85.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 82.68 | **91.14** | 80.3 / 90.2 / 104.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `732`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$233,953.40` vs AEMO Baseline `A$186,012.88` (**+47,940.52**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$228,256.11` vs AEMO Baseline `A$181,238.65` (**+47,017.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,166.96` vs AEMO Baseline `A$6,844.33` (**-677.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$234,316.78` (`516.6 MWh`) vs AEMO Baseline `A$205,120.61` (`657.9 MWh`) (**+29,196.17**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.92 | 11.47 | -3.8% |
| QLD1 | 12.28 | 10.32 | -16.0% |
| SA1 | 26.65 | 17.08 | -35.9% |
| TAS1 | 12.07 | 9.61 | -20.3% |
| VIC1 | 13.55 | 10.75 | -20.6% |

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
