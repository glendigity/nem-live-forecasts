# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T06:45:00+11:00`
- **Published (Sydney):** `2026-12-11T06:37:10.800230+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `33497f2d7465d616bd16ecdf7fc0addaa700188e77ab887e1f8a8ee691a37459`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0645.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 299.98 | **189.92** | 154.3 / 191.2 / 222.1 | +100.0 MW | +100.0 MW |
| **QLD1** | 273.70 | **183.76** | 144.7 / 183.0 / 224.0 | +85.0 MW | +100.0 MW |
| **SA1** | 187.50 | **140.90** | 100.7 / 139.9 / 181.5 | +100.0 MW | +0.0 MW |
| **TAS1** | 132.75 | **105.44** | 73.8 / 106.5 / 132.4 | +100.0 MW | +100.0 MW |
| **VIC1** | 89.53 | **89.64** | 65.0 / 88.3 / 115.3 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `798`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$279,082.13` vs AEMO Baseline `A$228,298.40` (**+50,783.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$272,961.28` vs AEMO Baseline `A$223,065.84` (**+49,895.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,503.14` vs AEMO Baseline `A$7,203.40` (**-700.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$228,426.99` (`107.4 MWh`) vs AEMO Baseline `A$205,262.01` (`311.3 MWh`) (**+23,164.98**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.36 | 11.44 | -7.5% |
| QLD1 | 12.66 | 10.42 | -17.6% |
| SA1 | 25.49 | 16.43 | -35.5% |
| TAS1 | 11.86 | 9.52 | -19.7% |
| VIC1 | 13.40 | 10.58 | -21.0% |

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
