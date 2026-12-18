# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T15:15:00+11:00`
- **Published (Sydney):** `2026-12-18T15:07:10.013835+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `c8d642b1461ca82597565a26eb3588586fea1d0cc1178641d05059307a2ed36f`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1515.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 63.77 | **107.66** | 76.4 / 107.0 / 139.6 | +0.0 MW | -100.0 MW |
| **QLD1** | 99.00 | **160.76** | 107.7 / 160.2 / 213.8 | +0.0 MW | -100.0 MW |
| **SA1** | -8.00 | **-11.08** | -18.7 / -10.2 / -7.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -47.25 | **-41.86** | -65.6 / -43.0 / -14.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-46.74** | -58.6 / -46.2 / -36.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2536` (`v3`: 825 · `v4`: 1516 · `v5`: 195)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,179,814.78` vs AEMO Baseline `A$973,987.97` (**+205,826.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,161,375.35` vs AEMO Baseline `A$955,061.48` (**+206,313.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,755.65` vs AEMO Baseline `A$35,590.83` (**-4,835.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,185,899.07` (`337.1 MWh`) vs AEMO Baseline `A$975,750.83` (`471.2 MWh`) (**+210,148.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.30 | 11.29 | -30.8% |
| QLD1 | 14.32 | 10.49 | -26.7% |
| SA1 | 42.21 | 35.55 | -15.8% |
| TAS1 | 15.58 | 12.07 | -22.5% |
| VIC1 | 15.65 | 12.64 | -19.3% |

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
