# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T07:50:00+11:00`
- **Published (Sydney):** `2026-12-14T07:42:21.748569+11:00` (**`+159s`** before interval start)
- **SHA-256 Digest:** `3376c553b004c253cca78c9b192022d30217abb1901c035945e27e7a8a103b06`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0750.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 107.00 | **107.32** | 95.9 / 107.2 / 119.3 | +0.0 MW | +100.0 MW |
| **QLD1** | 82.13 | **78.80** | 67.9 / 79.3 / 88.3 | +0.0 MW | +0.0 MW |
| **SA1** | 94.00 | **97.39** | 85.4 / 97.0 / 110.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 88.12 | **87.88** | 82.9 / 87.8 / 93.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 92.78 | **91.27** | 78.8 / 92.0 / 101.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1650` (`v3`: 825 · `v4`: 825)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$634,722.38` vs AEMO Baseline `A$490,429.50` (**+144,292.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$622,029.14` vs AEMO Baseline `A$478,085.91` (**+143,943.23**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$18,572.11` vs AEMO Baseline `A$20,434.41` (**-1,862.29**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$599,132.20` (`64.9 MWh`) vs AEMO Baseline `A$467,585.84` (`171.1 MWh`) (**+131,546.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.97 | 11.14 | -20.2% |
| QLD1 | 14.32 | 10.69 | -25.3% |
| SA1 | 27.43 | 19.14 | -30.2% |
| TAS1 | 13.93 | 12.01 | -13.8% |
| VIC1 | 17.35 | 13.61 | -21.6% |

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
