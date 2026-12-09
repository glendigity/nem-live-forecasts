# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T13:05:00+11:00`
- **Published (Sydney):** `2026-12-09T12:57:27.223932+11:00` (**`+153s`** before interval start)
- **SHA-256 Digest:** `67c8222b61f30b8aea9907c6c5cfc11755f79164c1c2124547adf174a5841337`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 43.41 | **39.54** | 17.2 / 41.7 / 55.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 38.61 | **33.99** | 20.5 / 34.8 / 45.6 | -100.0 MW | +0.0 MW |
| **SA1** | -290.67 | **-91.97** | -173.9 / -87.0 / -33.5 | -100.0 MW | -100.0 MW |
| **TAS1** | 0.04 | **0.23** | -4.7 / 0.5 / 3.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -59.03 | **-38.84** | -53.7 / -40.2 / -19.7 | +0.0 MW | -100.0 MW |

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
