# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T15:15:00+11:00`
- **Published (Sydney):** `2026-12-22T15:07:12.475310+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `8662b651e02bfe50efdd857e0a9f533190bab28cfa99152065ea129422c04ac0`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1515.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 100.05 | **102.21** | 90.8 / 102.3 / 113.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 92.53 | **96.02** | 86.8 / 95.6 / 106.6 | +0.0 MW | +0.0 MW |
| **SA1** | 120.44 | **169.30** | 97.2 / 159.8 / 276.8 | +0.0 MW | -100.0 MW |
| **TAS1** | 106.61 | **90.69** | 49.2 / 91.7 / 131.6 | -100.0 MW | -100.0 MW |
| **VIC1** | 110.90 | **126.11** | 49.4 / 117.8 / 232.2 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3646` (`v3`: 825 · `v4`: 1516 · `v5`: 1305)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,536,626.13` vs AEMO Baseline `A$1,286,870.38` (**+249,755.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,509,990.71` vs AEMO Baseline `A$1,260,180.52` (**+249,810.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,817.55` vs AEMO Baseline `A$45,771.01` (**-5,953.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,531,875.11` (`454.2 MWh`) vs AEMO Baseline `A$1,283,077.80` (`337.4 MWh`) (**+248,797.31**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.19 | 10.24 | -27.8% |
| QLD1 | 12.14 | 8.99 | -25.9% |
| SA1 | 33.68 | 27.68 | -17.8% |
| TAS1 | 16.77 | 12.89 | -23.2% |
| VIC1 | 19.07 | 13.78 | -27.8% |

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
