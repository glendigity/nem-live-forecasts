# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T18:15:00+11:00`
- **Published (Sydney):** `2026-12-08T18:07:36.866129+11:00` (**`+144s`** before interval start)
- **SHA-256 Digest:** `a5b01aac1c813ccf9c872c5c004f5b8e011cf35400eba7542fec0cfbf1ee6b25`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1815.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -6.37 | **39.69** | 8.4 / 38.1 / 76.1 | -100.0 MW | +0.0 MW |
| **QLD1** | -6.00 | **46.63** | 11.2 / 45.0 / 87.2 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-5.50** | -13.5 / -6.4 / 6.3 | -100.0 MW | -100.0 MW |
| **TAS1** | 0.06 | **1.83** | -4.1 / 0.9 / 11.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.88 | **-3.40** | -10.5 / -4.4 / 7.6 | -100.0 MW | +0.0 MW |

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
