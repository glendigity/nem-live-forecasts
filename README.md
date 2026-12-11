# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T11:15:00+11:00`
- **Published (Sydney):** `2026-12-11T11:07:09.265884+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `876d802deb996f57eb02596ea4180e5349a5467ffec349d24003929082310933`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1115.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.95 | **71.33** | 61.2 / 71.8 / 80.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 68.99 | **70.85** | 62.9 / 70.5 / 80.2 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **-3.50** | -8.1 / -3.5 / 1.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.75 | **-7.60** | -10.8 / -7.7 / -3.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.00 | **-7.42** | -13.1 / -7.2 / -2.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `27`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$-2,947.15` vs AEMO Baseline `A$8,377.30` (**-11,324.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$-3,247.68` vs AEMO Baseline `A$7,985.64` (**-11,233.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$284.50` vs AEMO Baseline `A$272.51` (**+11.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$372.20` (`324.5 MWh`) vs AEMO Baseline `A$-1,764.65` (`259.1 MWh`) (**+2,136.85**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 4.49 | 4.63 | +3.2% |
| QLD1 | 8.14 | 6.65 | -18.3% |
| SA1 | 6.88 | 5.01 | -27.1% |
| TAS1 | 6.54 | 4.99 | -23.7% |
| VIC1 | 7.11 | 6.25 | -12.1% |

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
