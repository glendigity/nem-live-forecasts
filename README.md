# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T03:50:00+11:00`
- **Published (Sydney):** `2026-12-09T03:42:09.425543+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `58ae95df68857e7360c8eb4efb205bcc9b56b380233b5bb1807bbc06a65d9593`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 78.95 | **76.97** | 70.4 / 77.0 / 83.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 72.50 | **74.68** | 68.6 / 74.5 / 81.3 | +0.0 MW | +0.0 MW |
| **SA1** | 79.43 | **78.83** | 68.7 / 78.5 / 89.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.12 | **72.12** | 65.6 / 72.3 / 77.7 | +100.0 MW | +0.0 MW |
| **VIC1** | 75.59 | **73.00** | 64.1 / 73.0 / 81.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `191`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$32,623.41` vs AEMO Baseline `A$27,172.25` (**+5,451.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$31,219.77` vs AEMO Baseline `A$25,903.67` (**+5,316.10**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,924.39` vs AEMO Baseline `A$2,191.01` (**-266.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$58,580.77` (`904.2 MWh`) vs AEMO Baseline `A$45,551.59` (`779.2 MWh`) (**+13,029.18**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.98 | 7.94 | -11.6% |
| QLD1 | 7.31 | 6.16 | -15.7% |
| SA1 | 8.46 | 5.35 | -36.8% |
| TAS1 | 19.25 | 12.15 | -36.9% |
| VIC1 | 18.14 | 11.61 | -36.0% |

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
