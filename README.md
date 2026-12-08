# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T04:15:00+11:00`
- **Published (Sydney):** `2026-12-09T04:13:52.393043+11:00` (**`+-232s`** before interval start)
- **SHA-256 Digest:** `3cb69f53c0535183c11f0b7b0c2c86c697dc2a73ea9c48d3463e259b08423602`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0415.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 78.93 | **79.87** | 74.8 / 79.8 / 85.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 72.50 | **76.25** | 71.5 / 76.0 / 81.7 | +0.0 MW | +0.0 MW |
| **SA1** | 77.43 | **78.85** | 72.7 / 78.7 / 85.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 72.14 | **73.13** | 68.7 / 73.4 / 76.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 74.11 | **74.23** | 68.1 / 74.3 / 79.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `196`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$33,140.77` vs AEMO Baseline `A$27,172.25` (**+5,968.52**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$31,728.80` vs AEMO Baseline `A$25,903.67` (**+5,825.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,945.54` vs AEMO Baseline `A$2,215.56` (**-270.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$62,115.49` (`895.2 MWh`) vs AEMO Baseline `A$47,992.37` (`779.2 MWh`) (**+14,123.12**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.89 | 7.90 | -11.2% |
| QLD1 | 7.27 | 6.15 | -15.5% |
| SA1 | 8.46 | 5.38 | -36.4% |
| TAS1 | 18.92 | 12.00 | -36.6% |
| VIC1 | 17.83 | 11.48 | -35.7% |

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
