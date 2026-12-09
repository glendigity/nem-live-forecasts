# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T00:35:00+11:00`
- **Published (Sydney):** `2026-12-10T00:27:12.847456+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `53c579ec6b84ad0e43ebfb21d4e7196798e479f898f7d1a4fc31ed286bbd6b2c`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0035.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 102.20 | **111.54** | 99.1 / 111.1 / 125.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.83 | **105.58** | 95.8 / 104.8 / 117.8 | +0.0 MW | +0.0 MW |
| **SA1** | 47.40 | **56.89** | 44.7 / 53.6 / 79.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 13.86 | **11.58** | 5.8 / 11.7 / 17.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **15.79** | 10.2 / 15.5 / 22.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `432`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$122,799.05` vs AEMO Baseline `A$102,597.62` (**+20,201.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$119,338.19` vs AEMO Baseline `A$99,609.63` (**+19,728.57**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,505.05` vs AEMO Baseline `A$4,053.24` (**-548.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$149,732.31` (`981.5 MWh`) vs AEMO Baseline `A$123,460.42` (`885.8 MWh`) (**+26,271.89**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.22 | 9.81 | -4.0% |
| QLD1 | 10.12 | 8.14 | -19.5% |
| SA1 | 18.89 | 12.95 | -31.4% |
| TAS1 | 13.55 | 10.76 | -20.6% |
| VIC1 | 14.12 | 11.29 | -20.1% |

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
