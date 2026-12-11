# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T10:00:00+11:00`
- **Published (Sydney):** `2026-12-12T09:52:09.578246+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `1401b16744d33ffef4270084b417e59c4f77de703d56d17dcc6d5a40eee9af51`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.24 | **83.17** | 72.0 / 83.7 / 92.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 86.12 | **82.56** | 71.3 / 83.2 / 92.0 | +0.0 MW | +0.0 MW |
| **SA1** | -4.32 | **-3.72** | -9.2 / -3.6 / 1.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 10.98 | **10.95** | 3.9 / 10.7 / 19.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 10.60 | **10.82** | 2.0 / 11.2 / 18.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1117` (`v3`: 825 · `v4`: 292)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$421,857.80` vs AEMO Baseline `A$347,257.83` (**+74,599.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$412,877.55` vs AEMO Baseline `A$338,806.01` (**+74,071.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,998.41` vs AEMO Baseline `A$11,063.22` (**-1,064.82**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$417,212.51` (`176.7 MWh`) vs AEMO Baseline `A$337,677.13` (`88.4 MWh`) (**+79,535.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.45 | 11.63 | -13.5% |
| QLD1 | 14.45 | 11.15 | -22.8% |
| SA1 | 24.84 | 17.08 | -31.2% |
| TAS1 | 13.35 | 10.56 | -20.9% |
| VIC1 | 17.20 | 12.94 | -24.8% |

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
