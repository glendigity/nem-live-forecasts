# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T06:10:00+11:00`
- **Published (Sydney):** `2026-12-09T06:02:11.308016+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `82e4eb60c41297f007c6206a89bdcb39f5d33e1cc502ce323edc90f6a59b7b93`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0610.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 89.00 | **88.95** | 76.9 / 88.7 / 102.0 | +100.0 MW | +100.0 MW |
| **QLD1** | 82.77 | **86.10** | 73.8 / 85.7 / 99.4 | +100.0 MW | +100.0 MW |
| **SA1** | 76.29 | **76.83** | 65.0 / 76.3 / 89.9 | +100.0 MW | +100.0 MW |
| **TAS1** | 72.64 | **67.64** | 55.0 / 68.0 / 79.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 77.18 | **75.31** | 63.2 / 75.0 / 87.8 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `218`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,705.60` vs AEMO Baseline `A$35,720.74` (**+17,984.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$51,985.29` vs AEMO Baseline `A$34,293.83` (**+17,691.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,023.09` vs AEMO Baseline `A$2,301.96` (**-278.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$58,452.95` (`560.7 MWh`) vs AEMO Baseline `A$47,598.25` (`657.7 MWh`) (**+10,854.70**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.88 | 7.97 | -10.2% |
| QLD1 | 7.31 | 6.25 | -14.6% |
| SA1 | 8.57 | 5.60 | -34.7% |
| TAS1 | 18.09 | 11.75 | -35.0% |
| VIC1 | 17.18 | 11.32 | -34.1% |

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
