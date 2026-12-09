# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T07:15:00+11:00`
- **Published (Sydney):** `2026-12-10T07:07:10.501760+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `659e7429b0caad3478c12506fbcf68c5cacaf1bc748beb44e1830d301c26d537`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0715.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.60 | **63.50** | 52.1 / 64.4 / 72.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 67.60 | **65.07** | 52.6 / 65.5 / 75.9 | +0.0 MW | +0.0 MW |
| **SA1** | 41.46 | **30.74** | 8.3 / 30.8 / 52.7 | +0.0 MW | +100.0 MW |
| **TAS1** | 24.11 | **15.89** | 2.8 / 15.8 / 29.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **14.61** | 9.1 / 14.8 / 19.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `516`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$171,391.98` vs AEMO Baseline `A$131,299.02` (**+40,092.96**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$167,439.45` vs AEMO Baseline `A$127,977.70` (**+39,461.75**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,798.93` vs AEMO Baseline `A$4,380.36` (**-581.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$157,267.31` (`448.2 MWh`) vs AEMO Baseline `A$126,785.59` (`557.7 MWh`) (**+30,481.72**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.43 | 9.57 | -8.3% |
| QLD1 | 10.00 | 7.88 | -21.1% |
| SA1 | 17.55 | 12.07 | -31.2% |
| TAS1 | 11.64 | 9.44 | -18.9% |
| VIC1 | 12.15 | 10.31 | -15.2% |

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
