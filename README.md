# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T19:45:00+11:00`
- **Published (Sydney):** `2026-12-11T19:37:09.287882+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `702eaa3b5ac5c33b9824dcccf447af8ec8799c584dda6b301657f6da1593c17e`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1945.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 182.40 | **178.62** | 163.4 / 178.7 / 193.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 182.00 | **193.30** | 178.4 / 192.1 / 211.5 | +0.0 MW | +0.0 MW |
| **SA1** | 120.44 | **140.77** | 121.6 / 136.7 / 172.7 | +0.0 MW | -100.0 MW |
| **TAS1** | 89.24 | **95.14** | 85.2 / 94.5 / 107.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 96.59 | **103.55** | 91.9 / 102.8 / 117.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `128`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$32,559.46` vs AEMO Baseline `A$2,023.04` (**+30,536.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$31,113.36` vs AEMO Baseline `A$324.12` (**+30,789.25**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,233.34` vs AEMO Baseline `A$2,240.74` (**-7.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$66,179.38` (`754.2 MWh`) vs AEMO Baseline `A$44,402.88` (`796.9 MWh`) (**+21,776.50**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.99 | 10.89 | -9.2% |
| QLD1 | 16.60 | 12.29 | -26.0% |
| SA1 | 23.81 | 19.47 | -18.3% |
| TAS1 | 20.87 | 14.61 | -30.0% |
| VIC1 | 42.30 | 27.38 | -35.3% |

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
