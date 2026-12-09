# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T11:20:00+11:00`
- **Published (Sydney):** `2026-12-09T11:12:50.795035+11:00` (**`+130s`** before interval start)
- **SHA-256 Digest:** `f9f4517f101f864134e0116d68a1c2e85f8c9f8c13dbccecce7baaef616e35f5`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1120.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 45.40 | **47.34** | 34.7 / 47.9 / 58.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 42.22 | **43.12** | 33.7 / 43.1 / 52.7 | +0.0 MW | +0.0 MW |
| **SA1** | -68.33 | **-54.28** | -76.6 / -53.6 / -33.5 | -100.0 MW | -100.0 MW |
| **TAS1** | 0.09 | **0.90** | -2.3 / 0.9 / 4.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -50.11 | **-34.56** | -49.7 / -34.8 / -18.5 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `277`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$80,610.45` vs AEMO Baseline `A$58,223.45` (**+22,386.99**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$78,333.44` vs AEMO Baseline `A$56,285.66` (**+22,047.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,291.26` vs AEMO Baseline `A$2,642.45` (**-351.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$75,773.24` (`191.0 MWh`) vs AEMO Baseline `A$53,152.48` (`302.2 MWh`) (**+22,620.76**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.47 | 9.25 | -11.7% |
| QLD1 | 8.30 | 7.01 | -15.6% |
| SA1 | 8.59 | 6.29 | -26.8% |
| TAS1 | 15.75 | 11.39 | -27.7% |
| VIC1 | 15.40 | 10.62 | -31.0% |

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
