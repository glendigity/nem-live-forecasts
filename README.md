# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T10:00:00+11:00`
- **Published (Sydney):** `2026-12-10T09:52:08.132639+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `2ee9040223c5a7ab69091107f5fa56ea903f0a053c4f63170c1812b6e0d1e9c1`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 56.01 | **60.38** | 50.8 / 59.9 / 71.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 55.53 | **57.09** | 48.6 / 56.8 / 66.7 | +0.0 MW | +0.0 MW |
| **SA1** | -7.01 | **-6.34** | -12.4 / -6.3 / -0.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -20.46 | **-16.74** | -22.9 / -17.6 / -7.4 | +0.0 MW | -100.0 MW |
| **VIC1** | -20.00 | **-16.47** | -23.3 / -16.9 / -8.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `546`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$176,743.37` vs AEMO Baseline `A$162,196.93` (**+14,546.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$172,589.98` vs AEMO Baseline `A$158,616.33` (**+13,973.65**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,961.12` vs AEMO Baseline `A$4,543.38` (**-582.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$167,967.63` (`380.8 MWh`) vs AEMO Baseline `A$154,784.20` (`376.8 MWh`) (**+13,183.43**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.37 | 9.56 | -7.8% |
| QLD1 | 9.95 | 7.95 | -20.1% |
| SA1 | 31.44 | 19.57 | -37.7% |
| TAS1 | 11.19 | 9.07 | -18.9% |
| VIC1 | 11.71 | 9.91 | -15.3% |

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
