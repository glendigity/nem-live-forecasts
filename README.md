# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T14:15:00+11:00`
- **Published (Sydney):** `2026-12-11T14:07:46.442086+11:00` (**`+134s`** before interval start)
- **SHA-256 Digest:** `7da73247ca0f7fbdf24c405135b7b8594a6b3241d69c066ad982a6d2560a0baa`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1415.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 90.83 | **88.99** | 71.3 / 89.8 / 104.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 86.11 | **87.81** | 74.1 / 87.6 / 102.8 | +0.0 MW | +0.0 MW |
| **SA1** | 30.01 | **25.85** | 1.2 / 28.1 / 43.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.06 | **-42.90** | -69.1 / -43.5 / -12.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -241.40 | **-77.99** | -152.6 / -68.8 / -36.7 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `63`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$-708.77` vs AEMO Baseline `A$12,215.99` (**-12,924.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$-1,156.08` vs AEMO Baseline `A$11,690.46` (**-12,846.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$793.72` vs AEMO Baseline `A$824.56` (**-30.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$4,545.89` (`349.3 MWh`) vs AEMO Baseline `A$672.29` (`247.7 MWh`) (**+3,873.60**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 3.60 | 3.52 | -2.3% |
| QLD1 | 7.68 | 5.70 | -25.9% |
| SA1 | 6.19 | 6.00 | -3.0% |
| TAS1 | 17.56 | 9.50 | -45.9% |
| VIC1 | 13.57 | 8.97 | -33.9% |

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
