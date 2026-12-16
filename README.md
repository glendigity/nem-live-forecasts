# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T04:15:00+11:00`
- **Published (Sydney):** `2026-12-17T04:07:46.897253+11:00` (**`+134s`** before interval start)
- **SHA-256 Digest:** `2325ad23a3fd18bb073124194ccbc2245acaeced63a98a644a7d316d0117cd57`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0415.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 125.50 | **119.64** | 109.5 / 120.2 / 127.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 107.45 | **109.33** | 101.4 / 109.4 / 116.9 | +0.0 MW | +0.0 MW |
| **SA1** | 99.97 | **106.03** | 95.8 / 105.3 / 118.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.05 | **75.28** | 69.7 / 74.8 / 82.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 39.72 | **47.76** | 38.9 / 46.6 / 60.0 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2128` (`v3`: 825 · `v4`: 1303)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,116,285.04` vs AEMO Baseline `A$904,883.92` (**+211,401.12**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,100,347.84` vs AEMO Baseline `A$888,762.32` (**+211,585.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$26,182.45` vs AEMO Baseline `A$30,762.13` (**-4,579.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,114,777.32` (`377.2 MWh`) vs AEMO Baseline `A$927,361.44` (`574.9 MWh`) (**+187,415.89**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.22 | 11.24 | -30.7% |
| QLD1 | 13.74 | 10.11 | -26.4% |
| SA1 | 48.26 | 40.64 | -15.8% |
| TAS1 | 14.69 | 12.21 | -16.9% |
| VIC1 | 16.77 | 13.42 | -19.9% |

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
