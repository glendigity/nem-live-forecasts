# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T03:15:00+11:00`
- **Published (Sydney):** `2026-12-10T03:07:12.099603+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `e20b93a153eae0b4031edfe29aac826f06df750d32ab2a742773cd95fdb86d4b`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0315.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 145.31 | **140.67** | 129.2 / 141.2 / 150.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 130.90 | **133.48** | 124.2 / 133.5 / 142.5 | +0.0 MW | +0.0 MW |
| **SA1** | 98.00 | **85.90** | 57.3 / 87.7 / 109.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.08 | **1.92** | -0.5 / 1.6 / 5.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **3.49** | -0.3 / 2.9 / 9.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `468`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$122,799.05` vs AEMO Baseline `A$102,168.40` (**+20,630.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$119,338.19` vs AEMO Baseline `A$99,172.08` (**+20,166.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,644.58` vs AEMO Baseline `A$4,210.60` (**-566.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$147,324.29` (`981.5 MWh`) vs AEMO Baseline `A$121,468.70` (`893.5 MWh`) (**+25,855.60**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.20 | 9.71 | -4.7% |
| QLD1 | 10.03 | 8.06 | -19.6% |
| SA1 | 18.55 | 12.76 | -31.2% |
| TAS1 | 12.68 | 10.15 | -19.9% |
| VIC1 | 13.27 | 10.81 | -18.5% |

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
