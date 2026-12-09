# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T03:40:00+11:00`
- **Published (Sydney):** `2026-12-10T03:32:07.917475+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `4365ec4363c69469c167d5e9395607e9fc063c33854ec5c6edbf630ab77b5054`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0340.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 130.00 | **131.81** | 117.9 / 132.3 / 144.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 120.90 | **126.46** | 114.0 / 126.6 / 138.4 | +0.0 MW | +0.0 MW |
| **SA1** | 52.30 | **63.38** | 53.7 / 60.5 / 82.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.08 | **1.67** | -1.0 / 1.2 / 6.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **3.98** | -0.2 / 3.2 / 10.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `474`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$125,065.27` vs AEMO Baseline `A$104,434.61` (**+20,630.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$121,587.73` vs AEMO Baseline `A$101,421.63` (**+20,166.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,666.36` vs AEMO Baseline `A$4,232.29` (**-565.92**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$154,423.59` (`963.4 MWh`) vs AEMO Baseline `A$126,577.85` (`875.5 MWh`) (**+27,845.74**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.33 | 9.78 | -5.3% |
| QLD1 | 10.15 | 8.14 | -19.8% |
| SA1 | 18.63 | 12.78 | -31.4% |
| TAS1 | 12.52 | 10.04 | -19.8% |
| VIC1 | 13.11 | 10.72 | -18.2% |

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
