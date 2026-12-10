# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T05:40:00+11:00`
- **Published (Sydney):** `2026-12-11T05:32:09.812959+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `d4cd79971b2a353755bbffe0e9a43baaf8d285088ede8e66b3f9a875ee839e74`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0540.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 223.14 | **188.25** | 150.3 / 189.3 / 224.0 | +0.0 MW | +100.0 MW |
| **QLD1** | 204.90 | **187.62** | 154.5 / 188.0 / 219.0 | +0.0 MW | +100.0 MW |
| **SA1** | 132.88 | **127.53** | 102.5 / 127.7 / 151.3 | +0.0 MW | +100.0 MW |
| **TAS1** | 88.32 | **84.94** | 70.6 / 85.3 / 97.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 96.20 | **97.84** | 76.7 / 97.1 / 120.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `780`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$264,415.18` vs AEMO Baseline `A$195,997.51` (**+68,417.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$258,441.84` vs AEMO Baseline `A$190,981.62` (**+67,460.22**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,393.59` vs AEMO Baseline `A$7,074.68` (**-681.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$232,464.82` (`250.7 MWh`) vs AEMO Baseline `A$204,098.46` (`546.3 MWh`) (**+28,366.36**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.78 | 11.33 | -3.8% |
| QLD1 | 12.21 | 10.25 | -16.0% |
| SA1 | 25.71 | 16.55 | -35.6% |
| TAS1 | 11.79 | 9.50 | -19.5% |
| VIC1 | 13.22 | 10.54 | -20.3% |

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
