# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T04:15:00+11:00`
- **Published (Sydney):** `2026-12-10T04:07:10.009121+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `4f30fec36050d4b0369927c3930288bb6eed5df112ebf3eb901c772b0beec766`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0415.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 150.39 | **136.76** | 115.2 / 138.1 / 154.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 137.22 | **133.08** | 112.7 / 134.0 / 150.4 | +0.0 MW | +0.0 MW |
| **SA1** | 60.01 | **60.79** | 52.0 / 60.2 / 71.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.06 | **1.37** | -1.2 / 1.1 / 5.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **2.61** | -1.0 / 2.1 / 8.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `480`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$125,065.27` vs AEMO Baseline `A$103,582.95` (**+21,482.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$121,587.73` vs AEMO Baseline `A$100,561.63` (**+21,026.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,683.75` vs AEMO Baseline `A$4,249.48` (**-565.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$154,290.97` (`963.4 MWh`) vs AEMO Baseline `A$126,668.24` (`883.1 MWh`) (**+27,622.74**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.36 | 9.79 | -5.5% |
| QLD1 | 10.14 | 8.13 | -19.8% |
| SA1 | 18.51 | 12.72 | -31.3% |
| TAS1 | 12.36 | 9.94 | -19.6% |
| VIC1 | 12.94 | 10.64 | -17.8% |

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
