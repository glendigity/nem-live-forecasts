# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T12:40:00+11:00`
- **Published (Sydney):** `2026-12-13T12:32:11.405233+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `cf2860f3715d89e4448b94d3b1b01bc3253f90b35dbce157084ba4a7ab5ea2d9`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1240.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 75.21 | **83.86** | 72.6 / 83.0 / 98.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 85.69 | **84.19** | 73.4 / 84.4 / 94.6 | +0.0 MW | +0.0 MW |
| **SA1** | 87.51 | **100.07** | 66.2 / 98.3 / 139.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 124.82 | **119.44** | 104.3 / 120.7 / 130.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 130.69 | **127.20** | 104.7 / 127.8 / 148.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1427` (`v3`: 825 · `v4`: 602)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$574,762.78` vs AEMO Baseline `A$466,943.08` (**+107,819.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$563,907.36` vs AEMO Baseline `A$456,585.62` (**+107,321.73**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$15,856.24` vs AEMO Baseline `A$17,263.96` (**-1,407.71**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$539,993.36` (`122.9 MWh`) vs AEMO Baseline `A$428,068.50` (`61.5 MWh`) (**+111,924.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.76 | 11.32 | -17.7% |
| QLD1 | 14.47 | 10.90 | -24.7% |
| SA1 | 27.52 | 19.71 | -28.4% |
| TAS1 | 14.03 | 12.06 | -14.0% |
| VIC1 | 17.71 | 14.02 | -20.8% |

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
