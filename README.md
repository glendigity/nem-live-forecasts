# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T20:00:00+11:00`
- **Published (Sydney):** `2026-12-28T19:52:09.986696+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `90d00bab9e790c11ee5f22b73f7541ee1c1bc1088a9db3ce27614a322a2c0a43`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-2000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 144.09 | **143.01** | 131.5 / 142.5 / 156.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 179.78 | **205.71** | 167.1 / 199.6 / 262.2 | +0.0 MW | +0.0 MW |
| **SA1** | 149.01 | **158.69** | 140.9 / 156.8 / 182.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 110.66 | **111.83** | 105.2 / 111.6 / 119.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 145.36 | **149.39** | 135.0 / 148.3 / 167.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5333` (`v3`: 825 · `v4`: 1516 · `v5`: 2992)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,111,588.69` vs AEMO Baseline `A$1,742,265.58` (**+369,323.12**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,072,541.56` vs AEMO Baseline `A$1,705,517.59` (**+367,023.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,976.40` vs AEMO Baseline `A$59,115.34` (**-7,138.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,142,715.27` (`616.5 MWh`) vs AEMO Baseline `A$1,776,630.16` (`624.2 MWh`) (**+366,085.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.36 | 9.38 | -24.1% |
| QLD1 | 10.49 | 7.88 | -24.9% |
| SA1 | 28.18 | 22.75 | -19.3% |
| TAS1 | 18.64 | 12.98 | -30.4% |
| VIC1 | 22.16 | 15.96 | -28.0% |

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
