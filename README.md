# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T21:10:00+11:00`
- **Published (Sydney):** `2026-12-13T21:02:10.617821+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `a568f9adc082e68f7bc817ddfd3a3e4686b663f1bc6032f06d7a9a8cca773fdd`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-2110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 180.01 | **175.90** | 160.9 / 175.8 / 191.4 | +100.0 MW | +100.0 MW |
| **QLD1** | 149.99 | **156.10** | 145.3 / 155.7 / 167.9 | +100.0 MW | +100.0 MW |
| **SA1** | 121.22 | **125.13** | 112.7 / 125.0 / 137.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 83.51 | **84.12** | 76.4 / 84.2 / 91.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 56.01 | **78.36** | 60.2 / 75.9 / 102.7 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1527` (`v3`: 825 · `v4`: 702)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$563,938.85` vs AEMO Baseline `A$436,134.96` (**+127,803.89**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$551,918.53` vs AEMO Baseline `A$424,446.79` (**+127,471.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,095.75` vs AEMO Baseline `A$18,829.40` (**-1,733.65**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$592,016.63` (`627.5 MWh`) vs AEMO Baseline `A$464,969.34` (`597.7 MWh`) (**+127,047.29**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.17 | 11.41 | -19.5% |
| QLD1 | 14.73 | 11.02 | -25.2% |
| SA1 | 28.76 | 20.10 | -30.1% |
| TAS1 | 14.24 | 12.24 | -14.0% |
| VIC1 | 17.89 | 14.07 | -21.3% |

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
