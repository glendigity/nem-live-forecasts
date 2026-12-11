# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T15:05:00+11:00`
- **Published (Sydney):** `2026-12-11T14:57:11.517495+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `f41c488644b8e96edd9daada28b887d2e93478d97cc46cb84614325d6cee4fca`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1505.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 51.00 | **66.25** | 50.9 / 65.0 / 86.3 | +0.0 MW | -100.0 MW |
| **QLD1** | 50.24 | **73.65** | 53.2 / 71.6 / 101.0 | +0.0 MW | -100.0 MW |
| **SA1** | 3.50 | **7.83** | -2.9 / 7.7 / 19.6 | -100.0 MW | -100.0 MW |
| **TAS1** | -15.84 | **-20.88** | -33.0 / -19.2 / -14.6 | -100.0 MW | +0.0 MW |
| **VIC1** | -65.87 | **-41.87** | -71.2 / -40.1 / -18.0 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `69`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$-1,290.04` vs AEMO Baseline `A$11,972.53` (**-13,262.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$-1,836.10` vs AEMO Baseline `A$11,339.92` (**-13,176.01**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,054.03` vs AEMO Baseline `A$1,045.65` (**+8.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$682.46` (`426.1 MWh`) vs AEMO Baseline `A$453.97` (`332.2 MWh`) (**+228.49**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 4.63 | 4.48 | -3.2% |
| QLD1 | 8.12 | 6.25 | -23.0% |
| SA1 | 6.88 | 6.71 | -2.5% |
| TAS1 | 17.70 | 9.92 | -44.0% |
| VIC1 | 18.76 | 9.88 | -47.3% |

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
