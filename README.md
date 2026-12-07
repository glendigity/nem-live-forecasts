# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T08:55:00+11:00`
- **Published (Sydney):** `2026-12-08T08:47:07.062808+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `92a7ee68d470cd2ef98df2ed819533e96e9f385fb12239a8c5454e049b0ab1c9`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0855.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 52.51 | **54.21** | 42.4 / 54.2 / 66.2 | +65.3 MW | +66.5 MW |
| **QLD1** | 24.81 | **29.49** | 23.7 / 27.9 / 40.7 | -19.5 MW | +29.1 MW |
| **SA1** | -20.00 | **-23.58** | -34.2 / -23.0 / -14.6 | -50.2 MW | -61.3 MW |
| **TAS1** | 43.88 | **41.16** | 30.6 / 41.5 / 50.8 | +100.0 MW | +100.0 MW |
| **VIC1** | 42.63 | **40.32** | 29.3 / 40.7 / 50.3 | +100.0 MW | +100.0 MW |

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
