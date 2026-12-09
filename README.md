# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T02:15:00+11:00`
- **Published (Sydney):** `2026-12-10T02:07:09.586621+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `f022a86ee4b87cad91dfb142f4fd2eca672a2a74c3dfafe05fd0927dea4e72da`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0215.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **122.65** | 113.3 / 122.6 / 132.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 117.55 | **124.82** | 115.9 / 124.6 / 134.5 | +0.0 MW | +0.0 MW |
| **SA1** | 48.05 | **53.75** | 47.7 / 52.7 / 63.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.08 | **1.76** | -0.6 / 1.5 / 5.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **2.92** | -0.5 / 2.4 / 7.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `456`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$122,799.05` vs AEMO Baseline `A$102,168.40` (**+20,630.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$119,338.19` vs AEMO Baseline `A$99,172.08` (**+20,166.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,595.23` vs AEMO Baseline `A$4,147.14` (**-551.91**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$153,090.58` (`981.5 MWh`) vs AEMO Baseline `A$125,748.61` (`893.5 MWh`) (**+27,341.96**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.32 | 9.79 | -5.1% |
| QLD1 | 10.06 | 8.09 | -19.5% |
| SA1 | 18.85 | 12.95 | -31.3% |
| TAS1 | 13.01 | 10.38 | -20.2% |
| VIC1 | 13.62 | 11.03 | -19.1% |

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
