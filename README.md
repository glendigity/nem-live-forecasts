# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T21:55:00+11:00`
- **Published (Sydney):** `2026-12-11T21:48:30.912902+11:00` (**`+90s`** before interval start)
- **SHA-256 Digest:** `5c4b00b6efd8f5a5a4d3a5f50a886aa26cd0b3cc5fd2c2debece2c13df4b84bc`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-2155.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 210.00 | **207.45** | 187.4 / 207.4 / 227.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 204.24 | **217.32** | 198.0 / 216.5 / 238.4 | +0.0 MW | +0.0 MW |
| **SA1** | 131.65 | **150.71** | 130.3 / 148.4 / 177.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 80.18 | **90.08** | 76.1 / 88.4 / 109.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 85.72 | **100.23** | 81.5 / 98.2 / 124.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-11 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `977` (`v3`: 825 · `v4`: 152)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$375,971.18` vs AEMO Baseline `A$265,471.91` (**+110,499.26**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$367,820.87` vs AEMO Baseline `A$257,801.26` (**+110,019.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$8,901.42` vs AEMO Baseline `A$9,712.00` (**-810.57**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$358,737.48` (`391.3 MWh`) vs AEMO Baseline `A$285,678.28` (`618.0 MWh`) (**+73,059.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.75 | 11.42 | -10.4% |
| QLD1 | 13.50 | 10.75 | -20.4% |
| SA1 | 25.31 | 17.08 | -32.5% |
| TAS1 | 12.99 | 10.22 | -21.4% |
| VIC1 | 17.06 | 12.75 | -25.2% |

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
