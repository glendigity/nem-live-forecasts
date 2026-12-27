# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T20:30:00+11:00`
- **Published (Sydney):** `2026-12-27T20:22:11.199282+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `eb83f15565544d61a801496de7bcd9b7774fe0057ac0adb7f78f22725e4adb65`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-2030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **111.47** | 97.2 / 111.7 / 125.6 | +100.0 MW | +100.0 MW |
| **QLD1** | 110.89 | **119.48** | 107.1 / 118.7 / 134.2 | +0.0 MW | +0.0 MW |
| **SA1** | 120.44 | **114.63** | 99.6 / 114.9 / 128.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 109.90 | **101.97** | 85.8 / 102.6 / 116.3 | +100.0 MW | +0.0 MW |
| **VIC1** | 119.33 | **113.05** | 98.2 / 113.2 / 127.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5064` (`v3`: 825 · `v4`: 1516 · `v5`: 2723)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,028,383.65` vs AEMO Baseline `A$1,682,902.58` (**+345,481.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,991,233.17` vs AEMO Baseline `A$1,647,497.73` (**+343,735.44**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,547.58` vs AEMO Baseline `A$57,022.79` (**-6,475.21**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,084,692.04` (`949.4 MWh`) vs AEMO Baseline `A$1,740,121.28` (`874.1 MWh`) (**+344,570.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.56 | 9.46 | -24.7% |
| QLD1 | 10.66 | 8.00 | -25.0% |
| SA1 | 28.08 | 23.31 | -17.0% |
| TAS1 | 19.12 | 13.27 | -30.6% |
| VIC1 | 22.74 | 16.40 | -27.9% |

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
