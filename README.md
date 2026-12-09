# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T21:05:00+11:00`
- **Published (Sydney):** `2026-12-09T20:57:15.091795+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `d57e4c5015ca13b9ffe313601114459d0dfa1c8eca1fd3af5ac38e038539e274`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-2105.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 102.20 | **105.66** | 97.9 / 105.2 / 115.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 99.86 | **110.39** | 102.5 / 109.3 / 121.9 | +0.0 MW | +0.0 MW |
| **SA1** | 40.68 | **53.20** | 40.8 / 51.3 / 71.5 | +0.0 MW | -100.0 MW |
| **TAS1** | 15.07 | **19.97** | 11.2 / 17.9 / 36.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **22.66** | 11.8 / 20.5 / 40.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `390`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$121,663.66` vs AEMO Baseline `A$101,863.88` (**+19,799.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$118,327.08` vs AEMO Baseline `A$98,925.89` (**+19,401.18**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,386.63` vs AEMO Baseline `A$3,925.57` (**-538.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$141,140.48` (`950.5 MWh`) vs AEMO Baseline `A$115,901.05` (`923.4 MWh`) (**+25,239.43**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.77 | 10.29 | -4.5% |
| QLD1 | 10.53 | 8.62 | -18.1% |
| SA1 | 18.59 | 12.95 | -30.4% |
| TAS1 | 14.00 | 11.04 | -21.2% |
| VIC1 | 14.49 | 11.38 | -21.5% |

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
