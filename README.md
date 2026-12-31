# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T14:30:00+11:00`
- **Published (Sydney):** `2026-12-31T14:23:07.972366+11:00` (**`+113s`** before interval start)
- **SHA-256 Digest:** `aa2e4d8b42315612494b0b3866ac618ba5f2b788a8bed60f2ffd05214a349191`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1430.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.15 | **84.72** | 72.0 / 84.1 / 99.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 68.58 | **72.44** | 60.0 / 71.4 / 88.0 | +0.0 MW | +0.0 MW |
| **SA1** | -198.00 | **-170.87** | -277.6 / -166.6 / -69.0 | -100.0 MW | -100.0 MW |
| **TAS1** | -12.94 | **-12.75** | -22.1 / -12.9 / -2.7 | -100.0 MW | -100.0 MW |
| **VIC1** | -12.11 | **-13.88** | -22.8 / -13.5 / -6.3 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6087` (`v3`: 825 · `v4`: 1516 · `v5`: 3746)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,413,711.45` vs AEMO Baseline `A$2,017,346.32` (**+396,365.13**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,368,321.90` vs AEMO Baseline `A$1,974,798.95` (**+393,522.96**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,222.24` vs AEMO Baseline `A$70,038.61` (**-8,816.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,442,622.77` (`572.6 MWh`) vs AEMO Baseline `A$2,047,217.76` (`527.4 MWh`) (**+395,405.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.98 | 9.23 | -23.0% |
| QLD1 | 10.97 | 8.15 | -25.7% |
| SA1 | 26.67 | 21.57 | -19.1% |
| TAS1 | 19.76 | 13.68 | -30.8% |
| VIC1 | 22.97 | 16.50 | -28.2% |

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
