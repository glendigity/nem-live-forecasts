# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T00:05:00+11:00`
- **Published (Sydney):** `2026-12-27T23:57:12.121426+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `e120101556222c3025a7c9cbca1848a95e9f9640d63344d71f77a6cc361dae9a`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0005.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.23 | **100.77** | 91.9 / 101.0 / 109.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.89 | **98.26** | 90.3 / 97.9 / 107.2 | +0.0 MW | +0.0 MW |
| **SA1** | 100.96 | **103.32** | 91.8 / 102.7 / 116.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 92.02 | **90.93** | 81.6 / 91.1 / 99.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 98.68 | **98.37** | 88.6 / 98.3 / 108.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5106` (`v3`: 825 · `v4`: 1516 · `v5`: 2765)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,047,232.80` vs AEMO Baseline `A$1,691,148.77` (**+356,084.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,009,898.99` vs AEMO Baseline `A$1,655,668.92` (**+354,230.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,623.13` vs AEMO Baseline `A$57,158.30` (**-6,535.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,086,017.65` (`750.5 MWh`) vs AEMO Baseline `A$1,742,009.60` (`792.8 MWh`) (**+344,008.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.54 | 9.44 | -24.7% |
| QLD1 | 10.64 | 7.99 | -25.0% |
| SA1 | 27.94 | 23.19 | -17.0% |
| TAS1 | 19.02 | 13.20 | -30.6% |
| VIC1 | 22.63 | 16.32 | -27.9% |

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
