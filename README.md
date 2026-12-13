# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T01:10:00+11:00`
- **Published (Sydney):** `2026-12-14T01:02:08.456230+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `6089aca953fbc51933af26cbe8d9fc8885d918a8e80b9f66caef7d3e0aa8315c`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.68 | **164.40** | 153.6 / 164.5 / 175.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 133.95 | **138.72** | 130.9 / 138.5 / 147.2 | +0.0 MW | +0.0 MW |
| **SA1** | 139.01 | **145.44** | 134.4 / 144.8 / 158.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 120.71 | **119.42** | 107.1 / 119.7 / 131.0 | +70.0 MW | +0.0 MW |
| **VIC1** | 137.28 | **137.86** | 128.8 / 138.0 / 146.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1575` (`v3`: 825 · `v4`: 750)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$605,831.17` vs AEMO Baseline `A$479,644.78` (**+126,186.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$593,463.35` vs AEMO Baseline `A$467,578.28` (**+125,885.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,372.33` vs AEMO Baseline `A$19,108.64` (**-1,736.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$588,457.63` (`317.5 MWh`) vs AEMO Baseline `A$458,599.95` (`271.0 MWh`) (**+129,857.67**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.20 | 11.35 | -20.1% |
| QLD1 | 14.59 | 10.90 | -25.3% |
| SA1 | 28.21 | 19.69 | -30.2% |
| TAS1 | 14.14 | 12.14 | -14.2% |
| VIC1 | 17.81 | 13.95 | -21.7% |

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
