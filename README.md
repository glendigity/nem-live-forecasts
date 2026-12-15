# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T14:25:00+11:00`
- **Published (Sydney):** `2026-12-15T14:18:47.253167+11:00` (**`+73s`** before interval start)
- **SHA-256 Digest:** `4f8648ca33e34fbe544403e644fd3bb7ddb269b36bf5a6406372591f498c3045`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-1425.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.30 | **113.89** | 100.7 / 113.8 / 127.7 | +0.0 MW | -100.0 MW |
| **QLD1** | 96.35 | **99.94** | 90.1 / 99.6 / 111.0 | +0.0 MW | -100.0 MW |
| **SA1** | 138.00 | **134.94** | 106.0 / 136.3 / 160.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.00 | **2.18** | -4.4 / 1.8 / 10.4 | +0.0 MW | +100.0 MW |
| **VIC1** | 0.00 | **2.44** | -8.1 / 2.7 / 11.9 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1997` (`v3`: 825 · `v4`: 1172)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,057,210.38` vs AEMO Baseline `A$922,805.23` (**+134,405.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,042,068.04` vs AEMO Baseline `A$907,572.19` (**+134,495.85**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$24,041.27` vs AEMO Baseline `A$28,043.58` (**-4,002.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,065,747.75` (`625.5 MWh`) vs AEMO Baseline `A$915,972.84` (`234.3 MWh`) (**+149,774.91**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.61 | 11.43 | -31.2% |
| QLD1 | 13.80 | 10.24 | -25.8% |
| SA1 | 50.14 | 42.33 | -15.6% |
| TAS1 | 14.72 | 12.04 | -18.2% |
| VIC1 | 16.81 | 13.25 | -21.2% |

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
