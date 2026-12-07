# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T09:05:00+11:00`
- **Published (Sydney):** `2026-12-08T08:57:10.771615+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `cf191c6851eb456b9cb98be5238b52e197870fd84063c1358715b193362e42c7`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0905.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 60.02 | **61.64** | 45.3 / 61.4 / 78.9 | +46.9 MW | +50.0 MW |
| **QLD1** | 27.00 | **35.91** | 25.7 / 32.9 / 55.8 | +92.8 MW | +29.1 MW |
| **SA1** | -15.45 | **-14.68** | -28.7 / -14.6 / -0.9 | -40.4 MW | -32.8 MW |
| **TAS1** | 53.05 | **47.26** | 28.8 / 48.4 / 62.4 | +100.0 MW | -29.0 MW |
| **VIC1** | 50.27 | **47.10** | 31.5 / 47.8 / 60.7 | +100.0 MW | +88.1 MW |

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
