# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T11:10:00+11:00`
- **Published (Sydney):** `2026-12-09T11:03:31.472361+11:00` (**`+89s`** before interval start)
- **SHA-256 Digest:** `9f7a07e9c3a39b0031544de246892c4ca91643c2f9e920793b96f04a9ac21ab2`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.06 | **51.02** | 42.4 / 51.4 / 58.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 44.70 | **46.10** | 39.6 / 46.0 / 53.0 | +0.0 MW | +0.0 MW |
| **SA1** | -52.00 | **-58.83** | -84.8 / -54.9 / -45.5 | -100.0 MW | -100.0 MW |
| **TAS1** | 0.09 | **1.21** | -1.7 / 1.1 / 4.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.35 | **-41.25** | -50.7 / -41.2 / -31.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `271`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$79,277.67` vs AEMO Baseline `A$55,757.95` (**+23,519.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$77,032.75` vs AEMO Baseline `A$53,861.82` (**+23,170.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,278.08` vs AEMO Baseline `A$2,625.64` (**-347.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$76,666.52` (`175.6 MWh`) vs AEMO Baseline `A$53,672.48` (`314.0 MWh`) (**+22,994.05**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.51 | 9.33 | -11.3% |
| QLD1 | 8.26 | 7.00 | -15.2% |
| SA1 | 8.24 | 6.25 | -24.2% |
| TAS1 | 15.56 | 11.02 | -29.2% |
| VIC1 | 15.46 | 10.68 | -30.9% |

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
