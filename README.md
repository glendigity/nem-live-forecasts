# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T12:55:00+11:00`
- **Published (Sydney):** `2026-12-09T12:47:26.535008+11:00` (**`+154s`** before interval start)
- **SHA-256 Digest:** `dfa7202fc2a479c8aec4b6dc58d6d77f0b76c9cafefc5d4a2c534822236d2c10`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1255.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.28 | **28.79** | 16.5 / 28.4 / 42.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 42.22 | **42.00** | 29.9 / 42.2 / 53.7 | +0.0 MW | +0.0 MW |
| **SA1** | -94.00 | **-58.55** | -91.7 / -59.4 / -23.1 | -100.0 MW | -100.0 MW |
| **TAS1** | -1.09 | **0.16** | -3.7 / 0.1 / 4.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.35 | **-43.43** | -52.9 / -42.9 / -35.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `295`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$89,657.86` vs AEMO Baseline `A$67,956.70` (**+21,701.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$87,264.19` vs AEMO Baseline `A$65,918.91` (**+21,345.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,359.97` vs AEMO Baseline `A$2,716.76` (**-356.79**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$87,702.45` (`298.6 MWh`) vs AEMO Baseline `A$65,928.98` (`394.4 MWh`) (**+21,773.47**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.22 | 9.17 | -10.2% |
| QLD1 | 8.21 | 6.93 | -15.6% |
| SA1 | 11.37 | 7.99 | -29.8% |
| TAS1 | 14.79 | 10.76 | -27.2% |
| VIC1 | 15.12 | 10.50 | -30.6% |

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
