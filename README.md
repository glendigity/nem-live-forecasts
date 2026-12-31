# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T16:40:00+11:00`
- **Published (Sydney):** `2026-12-31T16:32:29.245360+11:00` (**`+151s`** before interval start)
- **SHA-256 Digest:** `fb50c2bf39bf11795119c34be8bb1a63cfc7591ea2087a5a1789fe2298f6df61`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1640.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.77 | **98.30** | 88.1 / 98.0 / 109.2 | +0.0 MW | +100.0 MW |
| **QLD1** | 94.56 | **107.77** | 94.9 / 105.9 / 126.6 | +0.0 MW | +0.0 MW |
| **SA1** | -178.82 | **-144.68** | -243.0 / -133.7 / -72.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-10.49** | -18.7 / -9.9 / -4.6 | -100.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-26.98** | -45.8 / -27.7 / -5.9 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6112` (`v3`: 825 · `v4`: 1516 · `v5`: 3771)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,439,485.54` vs AEMO Baseline `A$2,036,847.33` (**+402,638.20**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,393,791.32` vs AEMO Baseline `A$1,993,924.43` (**+399,866.89**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,409.81` vs AEMO Baseline `A$70,238.24` (**-8,828.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,471,118.14` (`786.7 MWh`) vs AEMO Baseline `A$2,073,835.12` (`806.7 MWh`) (**+397,283.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.97 | 9.23 | -22.8% |
| QLD1 | 10.98 | 8.17 | -25.6% |
| SA1 | 26.68 | 21.69 | -18.7% |
| TAS1 | 19.71 | 13.67 | -30.7% |
| VIC1 | 22.91 | 16.46 | -28.2% |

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
