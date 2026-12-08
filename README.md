# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T22:45:00+11:00`
- **Published (Sydney):** `2026-12-08T22:37:08.395641+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `1d9b3184456a4d1b26ea25fbb94461979a9df8462904cdcf227f7615915ec1c1`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-2245.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.43 | **105.64** | 99.8 / 105.6 / 111.7 | +100.0 MW | +100.0 MW |
| **QLD1** | 93.09 | **96.53** | 91.7 / 96.1 / 102.7 | +0.0 MW | +0.0 MW |
| **SA1** | 87.03 | **91.10** | 82.9 / 90.4 / 101.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 75.47 | **77.56** | 72.2 / 77.2 / 84.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 81.18 | **84.60** | 75.7 / 83.9 / 95.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `131`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$28,993.71` vs AEMO Baseline `A$27,172.25` (**+1,821.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$27,648.40` vs AEMO Baseline `A$25,903.67` (**+1,744.73**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,717.88` vs AEMO Baseline `A$1,930.90` (**-213.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$70,147.77` (`967.5 MWh`) vs AEMO Baseline `A$51,925.81` (`779.2 MWh`) (**+18,221.97**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.97 | 9.40 | -14.3% |
| QLD1 | 9.00 | 7.24 | -19.6% |
| SA1 | 9.26 | 5.70 | -38.5% |
| TAS1 | 25.79 | 15.67 | -39.2% |
| VIC1 | 23.64 | 14.34 | -39.3% |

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
