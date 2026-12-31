# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T14:05:00+11:00`
- **Published (Sydney):** `2026-12-31T13:57:25.240883+11:00` (**`+155s`** before interval start)
- **SHA-256 Digest:** `7951cb6b5e8c6b54281d999802030c39c7044fd56f3cb09749f3a12e1c4c310e`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1405.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.15 | **86.54** | 76.0 / 86.0 / 99.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 0.02 | **49.02** | 10.4 / 50.2 / 83.6 | +100.0 MW | -100.0 MW |
| **SA1** | -188.00 | **-35.04** | -130.9 / -26.3 / 26.6 | +100.0 MW | -100.0 MW |
| **TAS1** | -2.44 | **-2.90** | -9.6 / -3.1 / 4.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -2.30 | **-3.85** | -10.9 / -3.6 / 2.2 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6082` (`v3`: 825 · `v4`: 1516 · `v5`: 3741)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,413,606.57` vs AEMO Baseline `A$2,017,907.29` (**+395,699.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,368,233.69` vs AEMO Baseline `A$1,975,443.25` (**+392,790.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,188.08` vs AEMO Baseline `A$70,003.69` (**-8,815.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,442,501.38` (`557.3 MWh`) vs AEMO Baseline `A$2,046,297.97` (`450.6 MWh`) (**+396,203.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.99 | 9.23 | -23.0% |
| QLD1 | 10.96 | 8.14 | -25.7% |
| SA1 | 26.69 | 21.58 | -19.1% |
| TAS1 | 19.76 | 13.68 | -30.8% |
| VIC1 | 22.98 | 16.51 | -28.2% |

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
