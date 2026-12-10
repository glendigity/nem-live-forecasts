# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T17:15:00+11:00`
- **Published (Sydney):** `2026-12-10T17:07:47.287706+11:00` (**`+133s`** before interval start)
- **SHA-256 Digest:** `c3e6ff260b735a77a417851eb7d34c98720713744a091a4fc2d2d224a26f5f19`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1715.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 64.08 | **70.72** | 60.1 / 69.8 / 84.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.51 | **97.71** | 78.9 / 93.9 / 130.0 | -35.3 MW | +0.0 MW |
| **SA1** | 3.00 | **11.16** | 1.0 / 9.5 / 27.4 | -100.0 MW | -100.0 MW |
| **TAS1** | -7.31 | **-7.00** | -10.6 / -6.9 / -4.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -55.15 | **-48.09** | -57.7 / -48.6 / -36.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `636`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$179,213.21` vs AEMO Baseline `A$166,648.71` (**+12,564.50**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$174,252.19` vs AEMO Baseline `A$162,409.29` (**+11,842.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$5,119.74` vs AEMO Baseline `A$5,695.11` (**-575.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$193,185.71` (`824.4 MWh`) vs AEMO Baseline `A$177,459.82` (`733.4 MWh`) (**+15,725.90**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.40 | 10.70 | -6.1% |
| QLD1 | 10.97 | 8.98 | -18.1% |
| SA1 | 27.21 | 17.10 | -37.2% |
| TAS1 | 12.07 | 9.45 | -21.7% |
| VIC1 | 13.27 | 10.61 | -20.0% |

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
