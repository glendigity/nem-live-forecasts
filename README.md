# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T04:35:00+11:00`
- **Published (Sydney):** `2026-12-27T04:27:14.322029+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `763877a8136ec0e07382cecee8fdb5727dfa4f311059d743534fe6a627f8d222`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-0435.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **100.58** | 90.2 / 100.8 / 110.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 86.81 | **88.79** | 80.2 / 88.6 / 98.0 | +100.0 MW | +0.0 MW |
| **SA1** | 106.10 | **112.14** | 96.1 / 110.9 / 132.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 91.77 | **89.93** | 79.5 / 89.9 / 100.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 99.64 | **99.22** | 87.3 / 98.9 / 112.3 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4884` (`v3`: 825 · `v4`: 1516 · `v5`: 2543)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,960,793.64` vs AEMO Baseline `A$1,623,799.97` (**+336,993.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,925,736.13` vs AEMO Baseline `A$1,590,243.60` (**+335,492.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,309.66` vs AEMO Baseline `A$55,529.13` (**-6,219.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,994,509.61` (`687.0 MWh`) vs AEMO Baseline `A$1,673,450.13` (`784.8 MWh`) (**+321,059.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.68 | 9.51 | -25.0% |
| QLD1 | 10.74 | 8.03 | -25.2% |
| SA1 | 28.80 | 23.91 | -17.0% |
| TAS1 | 19.47 | 13.38 | -31.3% |
| VIC1 | 23.29 | 16.72 | -28.2% |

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
