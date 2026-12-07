# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T08:50:00+11:00`
- **Published (Sydney):** `2026-12-08T08:42:08.229438+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `84206796d3e1030b27b015ac501bda5d8a312e3e2e35d5e35b20c1edebda799f`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0850.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 52.51 | **53.20** | 39.2 / 53.2 / 67.6 | +63.5 MW | +66.5 MW |
| **QLD1** | 27.00 | **31.44** | 25.4 / 29.9 / 43.0 | -18.5 MW | +29.1 MW |
| **SA1** | -80.01 | **-37.38** | -79.1 / -34.8 / -2.3 | -36.0 MW | -100.0 MW |
| **TAS1** | 34.51 | **35.00** | 27.8 / 34.3 / 44.9 | +32.5 MW | +19.6 MW |
| **VIC1** | 33.52 | **34.64** | 22.4 / 33.7 / 50.3 | +48.5 MW | +57.1 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `0`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$0.00` vs AEMO Baseline `A$0.00` (**+0.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$0.00` vs AEMO Baseline `A$0.00` (**+0.00**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$0.00` (`500.0 MWh`) vs AEMO Baseline `A$0.00` (`500.0 MWh`) (**+0.00**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `283`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | — | — | — |
| QLD1 | — | — | — |
| SA1 | — | — | — |
| TAS1 | — | — | — |
| VIC1 | — | — | — |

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
