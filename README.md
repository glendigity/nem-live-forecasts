# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T02:30:00+11:00`
- **Published (Sydney):** `2026-12-10T02:22:09.143451+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `fde71b7d636f59829f6300c0b64f87fa5e4a4abfd526f5ac3ed11ab6a54cf65b`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0230.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.13 | **124.26** | 113.5 / 124.8 / 133.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 118.81 | **121.64** | 112.5 / 121.8 / 130.0 | +0.0 MW | +0.0 MW |
| **SA1** | 50.75 | **53.76** | 48.0 / 53.4 / 60.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.06 | **1.34** | -1.3 / 1.3 / 4.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **2.38** | -1.0 / 2.0 / 7.0 | +0.0 MW | +0.0 MW |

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
