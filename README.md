# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T04:55:00+11:00`
- **Published (Sydney):** `2026-12-26T04:47:13.407601+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `0a923438ac6f3e49b891b4bb3f0b7a4c079f7e2e27416c73a4146ecd7e1fc668`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0455.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 96.90 | **81.96** | 68.5 / 82.5 / 94.2 | +100.0 MW | +100.0 MW |
| **QLD1** | 91.28 | **86.83** | 74.1 / 86.9 / 99.2 | +0.0 MW | +0.0 MW |
| **SA1** | 35.38 | **34.27** | 26.8 / 34.1 / 42.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.43 | **-0.95** | -5.6 / -1.0 / 3.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -0.56 | **-1.67** | -6.0 / -1.7 / 2.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4630` (`v3`: 825 · `v4`: 1516 · `v5`: 2289)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,916,729.64` vs AEMO Baseline `A$1,600,834.67` (**+315,894.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,883,375.88` vs AEMO Baseline `A$1,568,550.85` (**+314,825.04**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,125.20` vs AEMO Baseline `A$54,254.80` (**-6,129.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,939,156.39` (`732.0 MWh`) vs AEMO Baseline `A$1,631,528.22` (`681.8 MWh`) (**+307,628.17**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.99 | 9.70 | -25.3% |
| QLD1 | 11.01 | 8.21 | -25.4% |
| SA1 | 30.00 | 24.91 | -17.0% |
| TAS1 | 19.27 | 13.61 | -29.4% |
| VIC1 | 24.22 | 17.35 | -28.4% |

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
