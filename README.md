# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T18:35:00+11:00`
- **Published (Sydney):** `2026-12-08T18:27:09.651119+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `49c15c80a6205305943f9069d16beb9fa9fa123352b6150358b06ba218970cfb`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1835.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.90 | **88.57** | 70.9 / 86.5 / 113.8 | +0.0 MW | -100.0 MW |
| **QLD1** | 68.95 | **97.59** | 76.5 / 95.2 / 126.5 | +0.0 MW | -100.0 MW |
| **SA1** | -6.00 | **4.25** | -11.2 / 0.2 / 34.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.01 | **2.68** | -5.2 / 0.9 / 17.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **2.45** | -5.3 / 1.3 / 14.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `77`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$28,529.37` vs AEMO Baseline `A$22,808.73` (**+5,720.64**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$27,354.33` vs AEMO Baseline `A$21,681.82` (**+5,672.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,285.34` vs AEMO Baseline `A$1,448.69` (**-163.34**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$41,216.48` (`910.8 MWh`) vs AEMO Baseline `A$30,774.09` (`799.1 MWh`) (**+10,442.38**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.45 | 11.93 | -4.1% |
| QLD1 | 9.13 | 8.24 | -9.8% |
| SA1 | 5.63 | 4.96 | -11.9% |
| TAS1 | 36.28 | 21.68 | -40.3% |
| VIC1 | 30.43 | 19.45 | -36.1% |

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
