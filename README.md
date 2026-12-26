# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T06:15:00+11:00`
- **Published (Sydney):** `2026-12-27T06:07:17.856725+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `cbb32b9c84073c45fea45ab47855c02f68bb07b669b33a2d0a4c5d97b7cc0d08`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-0615.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **97.53** | 87.7 / 98.0 / 106.3 | +100.0 MW | +0.0 MW |
| **QLD1** | 84.64 | **83.66** | 75.8 / 83.9 / 90.8 | +0.0 MW | +0.0 MW |
| **SA1** | 109.22 | **110.13** | 97.2 / 109.8 / 124.3 | +100.0 MW | +100.0 MW |
| **TAS1** | 97.15 | **93.40** | 85.1 / 93.6 / 101.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 105.16 | **102.00** | 92.2 / 102.0 / 111.7 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4907` (`v3`: 825 · `v4`: 1516 · `v5`: 2566)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,997,610.49` vs AEMO Baseline `A$1,651,683.24` (**+345,927.26**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,962,169.65` vs AEMO Baseline `A$1,617,843.53` (**+344,326.12**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,347.55` vs AEMO Baseline `A$55,565.19` (**-6,217.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,989,101.32` (`271.2 MWh`) vs AEMO Baseline `A$1,671,291.33` (`477.5 MWh`) (**+317,809.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.65 | 9.50 | -24.9% |
| QLD1 | 10.72 | 8.01 | -25.3% |
| SA1 | 28.73 | 23.84 | -17.0% |
| TAS1 | 19.41 | 13.34 | -31.3% |
| VIC1 | 23.22 | 16.68 | -28.2% |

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
