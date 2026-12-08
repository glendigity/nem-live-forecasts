# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T19:25:00+11:00`
- **Published (Sydney):** `2026-12-08T19:17:09.066528+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `3e4b5f6a1fd733739c0e2d98c0f1d594624f56117daa685c7db3029dd48c8ea8`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1925.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 99.37 | **103.29** | 95.6 / 102.7 / 113.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.21 | **105.10** | 96.6 / 103.9 / 117.6 | +0.0 MW | +0.0 MW |
| **SA1** | 86.76 | **94.84** | 83.1 / 93.0 / 112.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 81.40 | **84.16** | 79.2 / 83.9 / 90.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 88.10 | **92.54** | 82.4 / 91.8 / 105.2 | +0.0 MW | +0.0 MW |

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
