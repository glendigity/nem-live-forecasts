# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T18:40:00+11:00`
- **Published (Sydney):** `2026-12-11T18:33:30.094473+11:00` (**`+90s`** before interval start)
- **SHA-256 Digest:** `a730f0657fa06efab13aed74c2d56d69f363a931a6b832cfb6f8e16c81bf5f2e`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1840.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 156.95 | **163.28** | 147.5 / 162.4 / 182.5 | +100.0 MW | +0.0 MW |
| **QLD1** | 162.81 | **182.47** | 164.8 / 179.6 / 209.5 | +0.0 MW | +0.0 MW |
| **SA1** | 170.70 | **225.50** | 164.9 / 211.8 / 331.4 | -100.0 MW | +0.0 MW |
| **TAS1** | 0.08 | **14.04** | -2.5 / 9.3 / 46.1 | -100.0 MW | -100.0 MW |
| **VIC1** | 0.08 | **19.78** | -0.3 / 16.2 / 50.3 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `116`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$35,919.93` vs AEMO Baseline `A$5,594.70` (**+30,325.23**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$34,640.50` vs AEMO Baseline `A$4,012.45` (**+30,628.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,174.40` vs AEMO Baseline `A$2,180.47` (**-6.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$64,404.50` (`717.6 MWh`) vs AEMO Baseline `A$40,873.22` (`722.8 MWh`) (**+23,531.28**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.14 | 10.55 | -13.1% |
| QLD1 | 16.40 | 11.86 | -27.7% |
| SA1 | 22.51 | 18.22 | -19.0% |
| TAS1 | 21.83 | 14.86 | -31.9% |
| VIC1 | 45.04 | 28.55 | -36.6% |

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
