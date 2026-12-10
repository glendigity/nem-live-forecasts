# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T19:25:00+11:00`
- **Published (Sydney):** `2026-12-10T19:17:08.473960+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `44d26514961dd7b7b780c227f2e010d285baa0a0dccdcceb376e08237a5ab5bc`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1925.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 160.00 | **176.29** | 150.0 / 174.6 / 208.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 173.97 | **209.16** | 179.2 / 204.0 / 254.7 | +100.0 MW | +0.0 MW |
| **SA1** | 76.56 | **116.43** | 84.0 / 112.7 / 159.1 | +0.0 MW | -100.0 MW |
| **TAS1** | 73.16 | **82.14** | 70.8 / 80.4 / 99.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 75.58 | **103.38** | 80.4 / 101.8 / 130.5 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `660`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$181,092.56` vs AEMO Baseline `A$161,367.23` (**+19,725.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$175,824.68` vs AEMO Baseline `A$156,843.00` (**+18,981.68**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$5,617.45` vs AEMO Baseline `A$6,239.62` (**-622.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$235,727.91` (`906.7 MWh`) vs AEMO Baseline `A$202,090.11` (`795.3 MWh`) (**+33,637.80**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.44 | 10.77 | -5.9% |
| QLD1 | 11.28 | 9.09 | -19.4% |
| SA1 | 27.51 | 17.70 | -35.7% |
| TAS1 | 12.06 | 9.59 | -20.5% |
| VIC1 | 13.34 | 10.64 | -20.2% |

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
