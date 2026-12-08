# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T19:15:00+11:00`
- **Published (Sydney):** `2026-12-08T19:07:08.710230+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `2848eaea5f8d3dd5b32f1914c4835174e5f6fbd9e79f9288f37d02b4cb7c536e`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1915.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 99.37 | **101.61** | 93.0 / 101.1 / 112.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.83 | **103.21** | 94.1 / 102.1 / 116.0 | +0.0 MW | +0.0 MW |
| **SA1** | 64.54 | **91.29** | 68.8 / 87.4 / 125.7 | -100.0 MW | -100.0 MW |
| **TAS1** | 43.75 | **85.13** | 55.9 / 85.2 / 114.0 | +0.0 MW | -100.0 MW |
| **VIC1** | 19.75 | **73.40** | 39.6 / 72.5 / 108.2 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `89`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$30,106.29` vs AEMO Baseline `A$27,355.01` (**+2,751.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$28,797.26` vs AEMO Baseline `A$26,094.77` (**+2,702.49**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,467.29` vs AEMO Baseline `A$1,645.30` (**-178.01**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$72,640.85` (`950.7 MWh`) vs AEMO Baseline `A$53,069.84` (`771.5 MWh`) (**+19,571.00**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.89 | 11.86 | -14.6% |
| QLD1 | 11.46 | 8.62 | -24.8% |
| SA1 | 8.48 | 5.73 | -32.4% |
| TAS1 | 34.21 | 19.76 | -42.2% |
| VIC1 | 29.39 | 18.21 | -38.0% |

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
