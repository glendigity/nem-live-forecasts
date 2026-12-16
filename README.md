# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T01:50:00+11:00`
- **Published (Sydney):** `2026-12-17T01:42:09.122573+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `616d9cc1119cb58d5eb73aec1edb1181bebf1c8323b22ab47a582fa9301cadef`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0150.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 125.96 | **120.07** | 112.1 / 120.4 / 127.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 107.85 | **109.98** | 103.5 / 109.9 / 116.6 | +0.0 MW | +0.0 MW |
| **SA1** | 116.43 | **119.67** | 110.2 / 119.1 / 131.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 97.34 | **95.79** | 90.1 / 95.9 / 101.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 108.05 | **106.23** | 99.1 / 106.3 / 113.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2100` (`v3`: 825 · `v4`: 1275)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,117,634.19` vs AEMO Baseline `A$911,837.28` (**+205,796.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,101,713.66` vs AEMO Baseline `A$895,807.34` (**+205,906.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$25,968.53` vs AEMO Baseline `A$30,549.67` (**-4,581.14**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,114,156.89` (`361.8 MWh`) vs AEMO Baseline `A$925,339.56` (`490.4 MWh`) (**+188,817.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.36 | 11.35 | -30.6% |
| QLD1 | 13.89 | 10.22 | -26.4% |
| SA1 | 48.81 | 41.15 | -15.7% |
| TAS1 | 14.85 | 12.33 | -16.9% |
| VIC1 | 16.90 | 13.52 | -20.0% |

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
