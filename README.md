# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T19:35:00+11:00`
- **Published (Sydney):** `2026-12-13T19:27:14.998030+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `fe7ef18178b0de8838d612b4b5b9e584059f8769e95ec7e3542e6beb8021c1fe`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1935.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 299.99 | **245.68** | 205.1 / 246.1 / 287.0 | +100.0 MW | +0.0 MW |
| **QLD1** | 253.61 | **228.02** | 192.6 / 228.3 / 263.3 | +100.0 MW | +100.0 MW |
| **SA1** | 170.44 | **151.75** | 114.2 / 152.1 / 188.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.20 | **74.36** | 69.9 / 74.0 / 80.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 78.98 | **115.52** | 89.3 / 113.4 / 146.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1504` (`v3`: 825 · `v4`: 679)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$544,452.78` vs AEMO Baseline `A$423,543.95` (**+120,908.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$532,588.30` vs AEMO Baseline `A$412,101.20` (**+120,487.10**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,060.32` vs AEMO Baseline `A$18,793.63` (**-1,733.32**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$600,216.42` (`729.7 MWh`) vs AEMO Baseline `A$466,294.96` (`646.5 MWh`) (**+133,921.47**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.75 | 11.33 | -17.6% |
| QLD1 | 14.63 | 10.99 | -24.8% |
| SA1 | 28.74 | 20.06 | -30.2% |
| TAS1 | 14.25 | 12.24 | -14.1% |
| VIC1 | 17.86 | 14.12 | -21.0% |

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
