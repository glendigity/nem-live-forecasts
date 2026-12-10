# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T17:05:00+11:00`
- **Published (Sydney):** `2026-12-10T16:57:16.720734+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `fac1b8d10492d0b0fcbadeae06a05ec636d3302e822895044568b104cf97d685`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1705.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.87 | **76.40** | 66.2 / 75.4 / 90.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 75.83 | **95.56** | 76.2 / 91.3 / 129.4 | +0.0 MW | +0.0 MW |
| **SA1** | 3.00 | **6.15** | -8.2 / 5.9 / 21.5 | -100.0 MW | -100.0 MW |
| **TAS1** | -14.94 | **-25.98** | -45.7 / -23.8 / -13.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.35 | **-43.66** | -53.8 / -43.7 / -33.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `630`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$179,188.71` vs AEMO Baseline `A$167,474.46` (**+11,714.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$174,277.70` vs AEMO Baseline `A$163,260.04` (**+11,017.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$5,000.78` vs AEMO Baseline `A$5,551.77` (**-550.98**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$191,262.34` (`778.3 MWh`) vs AEMO Baseline `A$176,480.16` (`710.4 MWh`) (**+14,782.18**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.42 | 10.72 | -6.1% |
| QLD1 | 10.98 | 8.99 | -18.1% |
| SA1 | 27.44 | 17.23 | -37.2% |
| TAS1 | 12.15 | 9.37 | -22.9% |
| VIC1 | 13.37 | 10.64 | -20.4% |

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
