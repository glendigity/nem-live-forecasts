# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T16:25:00+11:00`
- **Published (Sydney):** `2026-12-17T16:17:11.428021+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `7fbfebe7ad9516b0d4ab93653c24a088dccfa0da8053710d10ad5976d52fec32`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1625.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 108.23 | **119.69** | 102.4 / 118.8 / 140.2 | +0.0 MW | -100.0 MW |
| **QLD1** | 98.75 | **109.79** | 94.1 / 108.3 / 131.0 | -100.0 MW | -100.0 MW |
| **SA1** | -6.00 | **-6.79** | -16.1 / -5.7 / -1.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.02 | **10.54** | -15.1 / 10.9 / 37.9 | +0.0 MW | +100.0 MW |
| **VIC1** | -8.01 | **-7.84** | -14.6 / -7.3 / -3.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2270` (`v3`: 825 · `v4`: 1445)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,140,049.94` vs AEMO Baseline `A$931,442.44` (**+208,607.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,123,288.24` vs AEMO Baseline `A$914,381.99` (**+208,906.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,612.71` vs AEMO Baseline `A$33,379.67` (**-4,766.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,116,021.75` (`300.8 MWh`) vs AEMO Baseline `A$917,899.75` (`335.1 MWh`) (**+198,122.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.72 | 11.43 | -31.6% |
| QLD1 | 14.69 | 10.69 | -27.3% |
| SA1 | 45.82 | 38.64 | -15.7% |
| TAS1 | 15.58 | 12.36 | -20.7% |
| VIC1 | 16.14 | 12.99 | -19.6% |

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
