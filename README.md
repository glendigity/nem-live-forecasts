# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T12:05:00+11:00`
- **Published (Sydney):** `2026-12-09T11:57:59.468344+11:00` (**`+121s`** before interval start)
- **SHA-256 Digest:** `6e3d8775e36e9f20c6ce6010026d8e2d429bbba7ec2ed979f9ae52e61334fc3e`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1205.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 43.41 | **47.58** | 38.4 / 47.7 / 56.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 39.61 | **37.84** | 29.1 / 38.2 / 45.4 | -100.0 MW | +0.0 MW |
| **SA1** | -178.00 | **-120.18** | -194.4 / -114.3 / -60.5 | -100.0 MW | -100.0 MW |
| **TAS1** | 0.08 | **1.28** | -2.5 / 1.3 / 5.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.35 | **-38.78** | -49.7 / -38.9 / -27.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `283`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$82,210.45` vs AEMO Baseline `A$59,823.45` (**+22,386.99**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$79,916.77` vs AEMO Baseline `A$57,868.99` (**+22,047.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,312.52` vs AEMO Baseline `A$2,665.41` (**-352.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$78,021.51` (`206.4 MWh`) vs AEMO Baseline `A$55,511.63` (`317.6 MWh`) (**+22,509.88**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.41 | 9.25 | -11.1% |
| QLD1 | 8.24 | 6.99 | -15.3% |
| SA1 | 9.20 | 6.92 | -24.8% |
| TAS1 | 15.41 | 11.18 | -27.5% |
| VIC1 | 15.29 | 10.55 | -31.0% |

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
