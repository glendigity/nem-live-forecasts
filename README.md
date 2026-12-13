# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T11:35:00+11:00`
- **Published (Sydney):** `2026-12-13T11:27:12.426049+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `33a6f2f1e421aca34ff1e7b904e568190971538ab5cb283690463ce63a14ef21`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1135.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.25 | **85.08** | 74.6 / 85.5 / 94.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.64 | **78.43** | 70.9 / 78.1 / 87.3 | +0.0 MW | +0.0 MW |
| **SA1** | 111.11 | **129.66** | 98.1 / 126.6 / 171.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.33 | **90.70** | 85.7 / 90.6 / 96.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 90.14 | **92.41** | 82.9 / 91.9 / 103.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1409` (`v3`: 825 · `v4`: 584)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$580,252.32` vs AEMO Baseline `A$468,041.76` (**+112,210.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$569,455.23` vs AEMO Baseline `A$457,718.16` (**+111,737.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$15,455.06` vs AEMO Baseline `A$16,918.03` (**-1,462.98**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$552,976.80` (`69.1 MWh`) vs AEMO Baseline `A$441,012.73` (`48.0 MWh`) (**+111,964.08**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.84 | 11.38 | -17.8% |
| QLD1 | 14.58 | 10.96 | -24.8% |
| SA1 | 27.52 | 19.76 | -28.2% |
| TAS1 | 14.07 | 12.08 | -14.1% |
| VIC1 | 17.80 | 14.09 | -20.9% |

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
