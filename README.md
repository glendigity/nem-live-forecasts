# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T23:45:00+11:00`
- **Published (Sydney):** `2026-12-09T23:37:10.047992+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `9c602ec6e7f9b83133bc9dee14411c105e62045cb0f7a354b884b3f711b87aa2`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-2345.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.93 | **114.31** | 103.4 / 114.4 / 125.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.08 | **109.41** | 100.2 / 109.3 / 118.9 | +0.0 MW | +0.0 MW |
| **SA1** | 120.72 | **81.56** | 44.5 / 80.1 / 124.2 | +0.0 MW | +100.0 MW |
| **TAS1** | 0.12 | **12.58** | 1.3 / 9.1 / 35.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.13 | **19.87** | 6.9 / 16.9 / 41.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `426`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$122,700.52` vs AEMO Baseline `A$102,963.10` (**+19,737.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$119,259.26` vs AEMO Baseline `A$99,991.78` (**+19,267.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,486.51` vs AEMO Baseline `A$4,033.79` (**-547.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$148,585.37` (`980.1 MWh`) vs AEMO Baseline `A$122,756.61` (`887.2 MWh`) (**+25,828.76**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.27 | 9.86 | -3.9% |
| QLD1 | 10.21 | 8.20 | -19.7% |
| SA1 | 18.50 | 12.84 | -30.6% |
| TAS1 | 13.55 | 10.78 | -20.5% |
| VIC1 | 14.11 | 11.30 | -19.9% |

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
