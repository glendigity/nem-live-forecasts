# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T09:15:00+11:00`
- **Published (Sydney):** `2026-12-08T09:07:14.026552+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `6fab2d38812c3b693b72e973c57379c5ad1408d795c543bd662e9562c7092d9a`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0915.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.60 | **59.78** | 41.4 / 60.3 / 77.0 | +51.1 MW | +50.0 MW |
| **QLD1** | 27.00 | **35.38** | 24.9 / 33.0 / 53.7 | +96.6 MW | +23.6 MW |
| **SA1** | -15.45 | **-14.51** | -23.4 / -14.3 / -6.4 | -19.7 MW | -8.8 MW |
| **TAS1** | 72.12 | **45.17** | 19.9 / 44.8 / 72.6 | +100.0 MW | +91.0 MW |
| **VIC1** | 55.56 | **42.99** | 23.8 / 43.7 / 60.5 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `4`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$4,100.18` vs AEMO Baseline `A$4,194.38` (**-94.21**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$3,964.11` vs AEMO Baseline `A$4,055.56` (**-91.45**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$-1,500.54` (`385.7 MWh`) vs AEMO Baseline `A$-1,523.59` (`383.5 MWh`) (**+23.05**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 4.45 | 6.72 | +51.1% |
| QLD1 | 12.69 | 8.38 | -34.0% |
| SA1 | 16.15 | 6.79 | -57.9% |
| TAS1 | 4.67 | 2.81 | -39.9% |
| VIC1 | 4.50 | 3.25 | -27.8% |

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
