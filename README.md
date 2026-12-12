# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T16:05:00+11:00`
- **Published (Sydney):** `2026-12-12T15:57:08.491720+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `85cc3892b9ebf305d4936b20125b2c1b5d45c1000116b3f45599a05937e1c831`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1605.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 127.36 | **125.90** | 100.4 / 127.5 / 147.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 114.73 | **121.30** | 102.9 / 120.7 / 142.5 | +0.0 MW | +0.0 MW |
| **SA1** | 286.89 | **235.54** | 125.9 / 243.6 / 329.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -26.13 | **-5.62** | -31.7 / -8.0 / 28.7 | -100.0 MW | +0.0 MW |
| **VIC1** | -25.13 | **1.12** | -29.3 / -0.6 / 35.9 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1187` (`v3`: 825 · `v4`: 362)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$409,544.04` vs AEMO Baseline `A$335,933.12` (**+73,610.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$399,826.37` vs AEMO Baseline `A$326,737.55` (**+73,088.82**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,517.86` vs AEMO Baseline `A$11,584.45` (**-1,066.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$410,187.44` (`718.6 MWh`) vs AEMO Baseline `A$323,800.97` (`586.0 MWh`) (**+86,386.46**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.15 | 11.29 | -14.1% |
| QLD1 | 14.01 | 10.87 | -22.4% |
| SA1 | 25.11 | 17.47 | -30.4% |
| TAS1 | 13.05 | 10.33 | -20.9% |
| VIC1 | 16.66 | 12.54 | -24.7% |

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
