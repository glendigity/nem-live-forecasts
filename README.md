# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T11:15:00+11:00`
- **Published (Sydney):** `2026-12-14T11:07:22.812971+11:00` (**`+158s`** before interval start)
- **SHA-256 Digest:** `2057a767b3e2ba31c6c938fa8f86619aa7cf4dd77464794a2f653473613ea81f`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1115.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 102.39 | **104.82** | 90.3 / 105.0 / 119.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 86.01 | **89.43** | 79.5 / 89.1 / 100.8 | +0.0 MW | +0.0 MW |
| **SA1** | 18.93 | **37.61** | 15.1 / 31.8 / 80.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 40.00 | **12.50** | -10.3 / 12.9 / 35.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 1.00 | **2.13** | -8.1 / 2.4 / 11.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1691` (`v3`: 825 · `v4`: 866)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$631,064.29` vs AEMO Baseline `A$498,700.77` (**+132,363.52**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$618,103.75` vs AEMO Baseline `A$485,976.97` (**+132,126.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$19,962.20` vs AEMO Baseline `A$21,665.94` (**-1,703.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$621,438.94` (`209.7 MWh`) vs AEMO Baseline `A$486,047.16` (`176.7 MWh`) (**+135,391.78**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.72 | 10.96 | -20.1% |
| QLD1 | 14.11 | 10.57 | -25.1% |
| SA1 | 27.06 | 18.88 | -30.2% |
| TAS1 | 14.20 | 12.12 | -14.6% |
| VIC1 | 17.31 | 13.54 | -21.8% |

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
