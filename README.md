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

- **Last updated (Sydney):** `2026-12-09 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `212`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$44,610.58` vs AEMO Baseline `A$28,042.61` (**+16,567.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$43,023.61` vs AEMO Baseline `A$26,732.37` (**+16,291.25**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,002.16` vs AEMO Baseline `A$2,279.58` (**-277.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$57,212.36` (`705.3 MWh`) vs AEMO Baseline `A$43,673.87` (`767.5 MWh`) (**+13,538.49**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.94 | 8.00 | -10.6% |
| QLD1 | 7.32 | 6.23 | -14.9% |
| SA1 | 8.49 | 5.57 | -34.3% |
| TAS1 | 18.19 | 11.71 | -35.6% |
| VIC1 | 17.22 | 11.28 | -34.5% |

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
