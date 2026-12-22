# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T22:55:00+11:00`
- **Published (Sydney):** `2026-12-22T22:47:12.406832+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `bc5a588cc9f5fe3b31ec4f7e76ee886d5bee73f16cff69446919d5188aadc23a`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-2255.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **119.11** | 108.8 / 118.6 / 131.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 106.73 | **113.12** | 104.3 / 112.5 / 123.7 | +0.0 MW | +0.0 MW |
| **SA1** | 161.73 | **124.58** | 85.6 / 127.1 / 157.6 | +100.0 MW | +100.0 MW |
| **TAS1** | 105.92 | **102.76** | 85.0 / 103.5 / 118.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 119.72 | **116.48** | 101.1 / 116.4 / 132.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3732` (`v3`: 825 · `v4`: 1516 · `v5`: 1391)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,810,027.07` vs AEMO Baseline `A$1,512,147.78` (**+297,879.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,781,471.17` vs AEMO Baseline `A$1,483,791.96` (**+297,679.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,793.20` vs AEMO Baseline `A$48,808.00` (**-6,014.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,798,413.45` (`264.2 MWh`) vs AEMO Baseline `A$1,518,098.45` (`368.4 MWh`) (**+280,315.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.02 | 10.16 | -27.5% |
| QLD1 | 12.00 | 8.91 | -25.8% |
| SA1 | 35.52 | 29.25 | -17.7% |
| TAS1 | 18.05 | 14.10 | -21.9% |
| VIC1 | 27.66 | 19.66 | -28.9% |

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
