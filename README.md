# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T03:05:00+11:00`
- **Published (Sydney):** `2026-12-10T02:57:21.967666+11:00` (**`+159s`** before interval start)
- **SHA-256 Digest:** `3f55f1dc79ea2216fba81b38433c40536b665a43d1923c1d6ac487305c1ce973`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 111.56 | **118.70** | 104.3 / 118.7 / 133.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.08 | **114.25** | 102.3 / 114.0 / 126.9 | +0.0 MW | +0.0 MW |
| **SA1** | 60.01 | **59.30** | 43.4 / 58.6 / 77.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.08 | **1.67** | -0.9 / 1.4 / 5.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **3.37** | -0.5 / 2.8 / 9.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `462`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$122,799.05` vs AEMO Baseline `A$102,168.40` (**+20,630.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$119,338.19` vs AEMO Baseline `A$99,172.08` (**+20,166.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,618.44` vs AEMO Baseline `A$4,176.50` (**-558.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$150,319.12` (`981.5 MWh`) vs AEMO Baseline `A$123,662.93` (`893.5 MWh`) (**+26,656.20**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.30 | 9.77 | -5.2% |
| QLD1 | 10.06 | 8.08 | -19.7% |
| SA1 | 18.73 | 12.81 | -31.6% |
| TAS1 | 12.84 | 10.27 | -20.1% |
| VIC1 | 13.45 | 10.92 | -18.8% |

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
