# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T21:40:00+11:00`
- **Published (Sydney):** `2026-12-10T21:32:07.411068+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `3161bc50c19bc6803029f5809be808bd5e2b275771d89f5e4bcf4a4fbf3049b1`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-2140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 172.03 | **175.37** | 159.4 / 175.2 / 192.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 175.00 | **194.48** | 176.5 / 192.4 / 218.4 | +0.0 MW | +0.0 MW |
| **SA1** | 120.09 | **128.15** | 116.6 / 127.2 / 142.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 83.03 | **86.55** | 78.6 / 86.3 / 95.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 94.69 | **102.11** | 90.6 / 101.5 / 115.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `690`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$192,404.98` vs AEMO Baseline `A$163,989.64` (**+28,415.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$187,007.69` vs AEMO Baseline `A$159,332.08` (**+27,675.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$5,983.24` vs AEMO Baseline `A$6,626.46` (**-643.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$237,205.87` (`842.0 MWh`) vs AEMO Baseline `A$203,854.22` (`784.5 MWh`) (**+33,351.65**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.62 | 11.16 | -4.0% |
| QLD1 | 11.66 | 9.87 | -15.3% |
| SA1 | 27.37 | 17.51 | -36.0% |
| TAS1 | 12.30 | 9.72 | -21.0% |
| VIC1 | 13.67 | 10.77 | -21.3% |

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
