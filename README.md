# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T06:45:00+11:00`
- **Published (Sydney):** `2026-12-27T06:37:11.301922+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `39ca2607aea273fff84dfa8c5ac2e3d88b294bf035783317d68f8d3aed0f38a9`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-0645.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 101.89 | **82.75** | 69.3 / 83.5 / 94.3 | +70.0 MW | +100.0 MW |
| **QLD1** | 78.83 | **68.58** | 56.2 / 69.2 / 79.1 | +0.0 MW | +0.0 MW |
| **SA1** | 105.33 | **99.69** | 80.2 / 100.1 / 118.2 | +100.0 MW | +0.0 MW |
| **TAS1** | 92.45 | **86.25** | 70.7 / 87.3 / 98.7 | +0.0 MW | +100.0 MW |
| **VIC1** | 100.39 | **89.92** | 75.1 / 90.6 / 102.9 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4912` (`v3`: 825 · `v4`: 1516 · `v5`: 2571)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,009,990.80` vs AEMO Baseline `A$1,657,954.25` (**+352,036.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,974,415.56` vs AEMO Baseline `A$1,624,047.88` (**+350,367.68**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,346.16` vs AEMO Baseline `A$55,567.05` (**-6,220.90**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,990,344.91` (`125.4 MWh`) vs AEMO Baseline `A$1,670,999.45` (`405.2 MWh`) (**+319,345.46**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.64 | 9.49 | -24.9% |
| QLD1 | 10.71 | 8.00 | -25.3% |
| SA1 | 28.71 | 23.82 | -17.0% |
| TAS1 | 19.39 | 13.33 | -31.3% |
| VIC1 | 23.21 | 16.66 | -28.2% |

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
