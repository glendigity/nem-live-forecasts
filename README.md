# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T01:35:00+11:00`
- **Published (Sydney):** `2026-12-13T01:27:51.276332+11:00` (**`+129s`** before interval start)
- **SHA-256 Digest:** `373e9f02148781c79ca60fa204e5db56b1ceddaf7def858d9d2a315fd980bd3f`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0135.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 282.75 | **226.25** | 185.3 / 224.9 / 272.7 | +100.0 MW | +100.0 MW |
| **QLD1** | 225.79 | **204.74** | 169.1 / 204.0 / 242.7 | +0.0 MW | +100.0 MW |
| **SA1** | 252.96 | **230.71** | 188.5 / 229.0 / 278.3 | +85.0 MW | +0.0 MW |
| **TAS1** | 235.25 | **192.11** | 152.6 / 193.9 / 227.3 | +0.0 MW | +85.0 MW |
| **VIC1** | 268.73 | **223.63** | 188.0 / 222.9 / 261.9 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1290` (`v3`: 825 · `v4`: 465)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$538,141.61` vs AEMO Baseline `A$439,897.49` (**+98,244.12**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$527,822.66` vs AEMO Baseline `A$430,124.00` (**+97,698.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$12,892.50` vs AEMO Baseline `A$14,352.90` (**-1,460.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$501,315.64` (`303.5 MWh`) vs AEMO Baseline `A$392,042.12` (`243.4 MWh`) (**+109,273.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.57 | 11.47 | -15.5% |
| QLD1 | 14.71 | 10.99 | -25.3% |
| SA1 | 28.79 | 20.61 | -28.4% |
| TAS1 | 14.40 | 12.47 | -13.4% |
| VIC1 | 18.37 | 14.53 | -20.9% |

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
