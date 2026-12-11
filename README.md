# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T15:10:00+11:00`
- **Published (Sydney):** `2026-12-11T15:02:45.028987+11:00` (**`+135s`** before interval start)
- **SHA-256 Digest:** `9eb7f3af438a3a99557525cd517fbebb7a7a5dfa045429fcc11db3c382e913c9`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1510.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -7.49 | **51.16** | 13.2 / 53.1 / 81.8 | +0.0 MW | -100.0 MW |
| **QLD1** | -7.67 | **57.62** | 16.5 / 59.1 / 92.8 | +0.0 MW | -100.0 MW |
| **SA1** | -4.22 | **-1.82** | -10.5 / -2.3 / 8.6 | -100.0 MW | -100.0 MW |
| **TAS1** | -14.84 | **-30.96** | -51.8 / -28.5 / -17.8 | -100.0 MW | +0.0 MW |
| **VIC1** | -44.35 | **-53.77** | -72.9 / -52.8 / -37.4 | -100.0 MW | -100.0 MW |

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
