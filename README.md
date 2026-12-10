# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T18:40:00+11:00`
- **Published (Sydney):** `2026-12-10T18:32:14.693639+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `700831ba232ecf61b3b04ebe02ba3b0d73f5d466613249ae0d3967d1d7d18bac`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1840.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 124.88 | **136.25** | 114.4 / 134.5 / 164.1 | -100.0 MW | +0.0 MW |
| **QLD1** | 160.45 | **181.81** | 156.7 / 178.1 / 218.9 | +0.0 MW | +0.0 MW |
| **SA1** | 133.00 | **131.00** | 82.6 / 133.3 / 173.4 | +0.0 MW | -100.0 MW |
| **TAS1** | 0.12 | **19.11** | -4.7 / 15.0 / 55.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 10.50 | **41.86** | 12.1 / 39.0 / 79.4 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `654`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$177,511.05` vs AEMO Baseline `A$157,595.60` (**+19,915.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$172,329.45` vs AEMO Baseline `A$153,163.03` (**+19,166.42**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$5,583.51` vs AEMO Baseline `A$6,207.26` (**-623.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$221,470.81` (`894.0 MWh`) vs AEMO Baseline `A$192,904.05` (`827.9 MWh`) (**+28,566.76**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.39 | 10.76 | -5.5% |
| QLD1 | 11.12 | 9.07 | -18.4% |
| SA1 | 27.30 | 17.40 | -36.2% |
| TAS1 | 12.09 | 9.51 | -21.3% |
| VIC1 | 13.19 | 10.53 | -20.2% |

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
