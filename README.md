# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T01:10:00+11:00`
- **Published (Sydney):** `2026-12-30T01:02:09.606696+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `bb144c09c9c9d76fc1c60a48d622b94cc2c8cdded24d3ef9361b1150e141914b`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **112.05** | 103.8 / 112.3 / 119.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 113.76 | **113.69** | 105.9 / 113.4 / 122.2 | +0.0 MW | +0.0 MW |
| **SA1** | 42.66 | **40.12** | 33.0 / 40.3 / 46.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.11 | **34.61** | 3.2 / 36.6 / 62.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **0.64** | -3.2 / 0.4 / 5.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5667` (`v3`: 825 · `v4`: 1516 · `v5`: 3326)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,335,198.86` vs AEMO Baseline `A$1,939,975.57` (**+395,223.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,591.26` vs AEMO Baseline `A$1,899,989.87` (**+392,601.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,103.25` vs AEMO Baseline `A$64,075.09` (**-7,971.83**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,328,744.64` (`327.2 MWh`) vs AEMO Baseline `A$1,947,578.92` (`355.5 MWh`) (**+381,165.72**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.21 | 9.30 | -23.8% |
| QLD1 | 10.82 | 8.11 | -25.0% |
| SA1 | 27.60 | 22.29 | -19.2% |
| TAS1 | 19.64 | 13.61 | -30.7% |
| VIC1 | 24.10 | 17.31 | -28.2% |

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
