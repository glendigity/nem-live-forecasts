# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T11:55:00+11:00`
- **Published (Sydney):** `2026-12-11T11:47:20.698429+11:00` (**`+160s`** before interval start)
- **SHA-256 Digest:** `b0cb35f74929982f983b0450b88e4e80e1e8dfb32132784577e60db633a3597e`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1155.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 71.85 | **73.03** | 60.6 / 73.7 / 83.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 68.99 | **71.89** | 62.7 / 71.5 / 82.7 | +0.0 MW | +0.0 MW |
| **SA1** | 3.50 | **10.89** | 1.5 / 9.5 / 25.2 | +85.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-7.62** | -11.3 / -7.6 / -3.9 | -100.0 MW | +0.0 MW |
| **VIC1** | -7.56 | **-10.12** | -19.2 / -9.3 / -3.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `33`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$-4,100.57` vs AEMO Baseline `A$8,418.97` (**-12,519.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$-4,426.63` vs AEMO Baseline `A$8,018.97` (**-12,445.60**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$330.31` vs AEMO Baseline `A$329.73` (**+0.58**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$-242.38` (`347.0 MWh`) vs AEMO Baseline `A$-1,806.71` (`266.8 MWh`) (**+1,564.33**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 4.17 | 4.39 | +5.2% |
| QLD1 | 7.66 | 6.17 | -19.5% |
| SA1 | 6.14 | 4.62 | -24.7% |
| TAS1 | 6.34 | 4.90 | -22.6% |
| VIC1 | 6.80 | 5.88 | -13.6% |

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
