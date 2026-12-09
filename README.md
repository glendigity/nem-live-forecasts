# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T09:10:00+11:00`
- **Published (Sydney):** `2026-12-10T09:02:09.207473+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `b4348a9950b4b0193c3094c1b1674cc1d448b6dc48aea38e5abe48c2254fda44`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0910.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 60.02 | **64.23** | 53.5 / 64.1 / 75.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 57.45 | **59.78** | 50.0 / 59.3 / 71.4 | +0.0 MW | +0.0 MW |
| **SA1** | 80.22 | **36.89** | -12.7 / 33.3 / 99.6 | +0.0 MW | +85.0 MW |
| **TAS1** | -7.31 | **-6.94** | -10.4 / -6.9 / -3.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -7.48 | **-7.22** | -13.8 / -7.1 / -1.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `540`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$176,280.37` vs AEMO Baseline `A$161,693.59` (**+14,586.78**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$172,151.98` vs AEMO Baseline `A$158,120.07` (**+14,031.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,927.08` vs AEMO Baseline `A$4,510.83` (**-583.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$167,801.06` (`391.2 MWh`) vs AEMO Baseline `A$154,385.33` (`384.5 MWh`) (**+13,415.73**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.43 | 9.57 | -8.3% |
| QLD1 | 10.00 | 7.98 | -20.2% |
| SA1 | 31.49 | 19.57 | -37.9% |
| TAS1 | 11.30 | 9.16 | -19.0% |
| VIC1 | 11.80 | 9.99 | -15.4% |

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
