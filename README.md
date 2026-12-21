# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T11:00:00+11:00`
- **Published (Sydney):** `2026-12-22T10:52:04.863123+11:00` (**`+176s`** before interval start)
- **SHA-256 Digest:** `9f5508d08226dee244aa4c854527b6aa8e4e82ef5e6c061e1271a3eb009a4eb0`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1100.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 71.17 | **75.92** | 64.2 / 75.6 / 89.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 72.73 | **76.84** | 67.2 / 76.5 / 87.9 | +0.0 MW | +0.0 MW |
| **SA1** | 63.56 | **0.15** | -32.8 / -4.1 / 50.5 | +0.0 MW | +100.0 MW |
| **TAS1** | -7.31 | **10.84** | -9.7 / 4.6 / 52.4 | +0.0 MW | -100.0 MW |
| **VIC1** | -127.39 | **61.38** | -10.0 / 62.1 / 113.4 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3596` (`v3`: 825 · `v4`: 1516 · `v5`: 1255)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,515,478.57` vs AEMO Baseline `A$1,268,211.86` (**+247,266.71**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,489,268.99` vs AEMO Baseline `A$1,242,116.99` (**+247,152.00**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,195.99` vs AEMO Baseline `A$45,154.63` (**-5,958.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,531,426.58` (`498.1 MWh`) vs AEMO Baseline `A$1,278,835.07` (`313.9 MWh`) (**+252,591.50**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.33 | 10.29 | -28.2% |
| QLD1 | 12.25 | 9.07 | -25.9% |
| SA1 | 33.60 | 27.68 | -17.6% |
| TAS1 | 16.50 | 12.68 | -23.1% |
| VIC1 | 18.26 | 13.27 | -27.3% |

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
