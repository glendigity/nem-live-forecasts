# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T14:30:00+11:00`
- **Published (Sydney):** `2026-12-09T14:22:48.341932+11:00` (**`+132s`** before interval start)
- **SHA-256 Digest:** `20735ce1d9ae5d280ac1d80a6acde07dd65f1bed9a7a8781c0a7eb428311585c`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1430.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -7.78 | **1.95** | -8.2 / 0.3 / 17.7 | -100.0 MW | +0.0 MW |
| **QLD1** | 80.73 | **88.77** | 61.6 / 86.1 / 125.7 | +0.0 MW | +0.0 MW |
| **SA1** | -290.67 | **-197.63** | -343.2 / -181.3 / -98.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-6.64** | -11.5 / -6.4 / -2.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -63.60 | **-63.64** | -75.0 / -62.8 / -55.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `313`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$110,843.25` vs AEMO Baseline `A$91,165.34` (**+19,677.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$108,166.25` vs AEMO Baseline `A$88,852.55` (**+19,313.70**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,438.37` vs AEMO Baseline `A$2,800.82` (**-362.45**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$110,675.66` (`543.1 MWh`) vs AEMO Baseline `A$86,377.31` (`597.8 MWh`) (**+24,298.35**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.88 | 9.15 | -7.4% |
| QLD1 | 8.49 | 7.10 | -16.4% |
| SA1 | 13.07 | 9.53 | -27.1% |
| TAS1 | 13.95 | 10.19 | -27.0% |
| VIC1 | 14.54 | 10.19 | -29.9% |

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
