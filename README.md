# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T02:05:00+11:00`
- **Published (Sydney):** `2026-12-19T01:57:09.027190+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `e2b4df5570306a894d693885cbbac2ae9e6b0d4c387792ea446c87b96af54995`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0205.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 123.30 | **110.80** | 99.7 / 111.6 / 119.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **103.78** | 96.2 / 103.9 / 110.9 | +0.0 MW | +0.0 MW |
| **SA1** | 98.00 | **95.24** | 83.3 / 95.8 / 104.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 97.94 | **86.03** | 62.1 / 89.1 / 100.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 103.75 | **87.64** | 63.1 / 90.7 / 103.2 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2665` (`v3`: 825 · `v4`: 1516 · `v5`: 324)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,241,070.84` vs AEMO Baseline `A$1,009,584.42` (**+231,486.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,221,439.96` vs AEMO Baseline `A$989,803.50` (**+231,636.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,417.73` vs AEMO Baseline `A$36,339.53` (**-4,921.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,212,729.20` (`78.2 MWh`) vs AEMO Baseline `A$998,438.12` (`213.8 MWh`) (**+214,291.08**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.30 | 11.36 | -30.3% |
| QLD1 | 14.35 | 10.48 | -27.0% |
| SA1 | 40.71 | 34.13 | -16.2% |
| TAS1 | 15.41 | 12.01 | -22.0% |
| VIC1 | 15.53 | 12.53 | -19.4% |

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
