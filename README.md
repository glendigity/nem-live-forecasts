# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T22:05:00+11:00`
- **Published (Sydney):** `2026-12-09T21:57:08.757631+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `38313ca5286267040091ed1d0a60b9358ee3b63b7399c7a86eb3ec0728eaebdf`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-2205.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.93 | **113.77** | 106.1 / 113.7 / 121.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 108.00 | **114.29** | 107.3 / 113.8 / 122.8 | +0.0 MW | +0.0 MW |
| **SA1** | 53.54 | **55.38** | 48.2 / 55.3 / 62.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.14 | **4.04** | -0.6 / 2.9 / 12.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **5.32** | 0.1 / 4.4 / 13.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `402`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$121,518.11` vs AEMO Baseline `A$102,411.06` (**+19,107.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$118,111.66` vs AEMO Baseline `A$99,456.40` (**+18,655.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,434.49` vs AEMO Baseline `A$3,978.10` (**-543.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$148,738.81` (`998.2 MWh`) vs AEMO Baseline `A$122,162.59` (`905.3 MWh`) (**+26,576.21**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.71 | 10.21 | -4.7% |
| QLD1 | 10.44 | 8.54 | -18.2% |
| SA1 | 18.61 | 12.94 | -30.4% |
| TAS1 | 13.71 | 10.91 | -20.4% |
| VIC1 | 14.25 | 11.36 | -20.3% |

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
