# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T05:40:00+11:00`
- **Published (Sydney):** `2026-12-10T05:32:10.197273+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `4d7b7cd50bc97a6ec449a8b1fe69f2ad040e293e9d0ef5bda464fc74ac704fa0`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0540.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.67 | **137.38** | 124.2 / 137.8 / 149.3 | +100.0 MW | +100.0 MW |
| **QLD1** | 127.22 | **130.56** | 119.7 / 130.6 / 141.2 | +100.0 MW | +100.0 MW |
| **SA1** | 54.80 | **63.09** | 53.0 / 61.0 / 79.7 | +100.0 MW | +0.0 MW |
| **TAS1** | 0.12 | **4.95** | -1.4 / 3.1 / 17.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.13 | **9.51** | 1.2 / 7.4 / 24.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `492`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$132,228.16` vs AEMO Baseline `A$103,582.95` (**+28,645.21**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$128,692.30` vs AEMO Baseline `A$100,561.63` (**+28,130.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,723.95` vs AEMO Baseline `A$4,291.90` (**-567.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$152,816.66` (`900.1 MWh`) vs AEMO Baseline `A$126,442.02` (`883.1 MWh`) (**+26,374.65**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.44 | 9.65 | -7.6% |
| QLD1 | 10.07 | 7.98 | -20.8% |
| SA1 | 18.17 | 12.44 | -31.5% |
| TAS1 | 12.06 | 9.73 | -19.3% |
| VIC1 | 12.63 | 10.47 | -17.1% |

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
