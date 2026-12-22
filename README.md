# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T16:25:00+11:00`
- **Published (Sydney):** `2026-12-22T16:17:13.791159+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `1ca8f4e6c483c09927893e7b6fa94cf01387695a415a8f59be26819293e6b02a`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1625.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 89.13 | **102.23** | 88.7 / 100.8 / 120.9 | +0.0 MW | -100.0 MW |
| **QLD1** | 75.83 | **89.03** | 77.3 / 87.3 / 106.6 | -100.0 MW | -100.0 MW |
| **SA1** | 0.00 | **25.08** | -12.5 / 12.9 / 103.6 | -100.0 MW | -100.0 MW |
| **TAS1** | -7.31 | **5.17** | -11.5 / -1.6 / 45.1 | -100.0 MW | +0.0 MW |
| **VIC1** | -6.84 | **-70.63** | -155.0 / -78.1 / 44.7 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3657` (`v3`: 825 · `v4`: 1516 · `v5`: 1316)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,573,872.15` vs AEMO Baseline `A$1,311,230.00` (**+262,642.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,546,986.74` vs AEMO Baseline `A$1,284,306.80` (**+262,679.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$40,500.17` vs AEMO Baseline `A$46,467.95` (**-5,967.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,602,555.02` (`601.1 MWh`) vs AEMO Baseline `A$1,338,899.09` (`519.1 MWh`) (**+263,655.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.17 | 10.23 | -27.8% |
| QLD1 | 12.11 | 8.98 | -25.8% |
| SA1 | 34.96 | 28.86 | -17.5% |
| TAS1 | 16.79 | 12.90 | -23.1% |
| VIC1 | 20.05 | 14.69 | -26.7% |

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
