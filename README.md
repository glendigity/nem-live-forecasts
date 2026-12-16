# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T02:30:00+11:00`
- **Published (Sydney):** `2026-12-17T02:22:50.538466+11:00` (**`+130s`** before interval start)
- **SHA-256 Digest:** `a65e1b6c6cfcabe33720fd8543a2a219ff61a833929bd2483aca413a12f85e3b`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0230.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.02 | **113.67** | 106.1 / 113.9 / 120.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 103.65 | **106.31** | 100.1 / 106.3 / 112.6 | +0.0 MW | +0.0 MW |
| **SA1** | 105.66 | **111.48** | 103.0 / 110.8 / 121.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 89.14 | **89.49** | 85.0 / 89.2 / 95.0 | +0.0 MW | -100.0 MW |
| **VIC1** | 98.64 | **98.75** | 92.1 / 98.8 / 105.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2105` (`v3`: 825 · `v4`: 1280)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,117,634.19` vs AEMO Baseline `A$911,837.28` (**+205,796.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,101,713.66` vs AEMO Baseline `A$895,807.34` (**+205,906.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$26,019.28` vs AEMO Baseline `A$30,600.43` (**-4,581.14**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,114,259.98` (`361.8 MWh`) vs AEMO Baseline `A$925,818.82` (`490.4 MWh`) (**+188,441.16**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.34 | 11.33 | -30.6% |
| QLD1 | 13.86 | 10.20 | -26.4% |
| SA1 | 48.70 | 41.06 | -15.7% |
| TAS1 | 14.82 | 12.31 | -16.9% |
| VIC1 | 16.88 | 13.50 | -20.0% |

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
