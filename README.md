# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T20:35:00+11:00`
- **Published (Sydney):** `2026-12-08T20:27:10.754457+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `a3ab5c19b90137b0cd5ffb61cb5a6100bebae594dce819a734225d4c92a9c95d`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-2035.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.44 | **105.66** | 99.0 / 105.4 / 113.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.21 | **98.48** | 93.1 / 97.7 / 106.5 | +0.0 MW | +0.0 MW |
| **SA1** | 89.71 | **90.59** | 84.1 / 90.3 / 98.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 86.85 | **87.32** | 82.6 / 87.4 / 91.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 94.30 | **94.30** | 88.1 / 94.1 / 101.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 20:25 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `105`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$28,167.64` vs AEMO Baseline `A$27,172.25` (**+995.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$26,830.67` vs AEMO Baseline `A$25,903.67` (**+926.99**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,612.02` vs AEMO Baseline `A$1,813.55` (**-201.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$72,795.38` (`976.5 MWh`) vs AEMO Baseline `A$53,562.94` (`779.2 MWh`) (**+19,232.44**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.46 | 10.78 | -13.5% |
| QLD1 | 10.53 | 8.14 | -22.7% |
| SA1 | 9.66 | 5.80 | -40.0% |
| TAS1 | 30.68 | 18.20 | -40.7% |
| VIC1 | 28.01 | 16.61 | -40.7% |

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
