# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T19:10:00+11:00`
- **Published (Sydney):** `2026-12-30T19:02:13.889136+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `f5f2749bc9fff4a624f0bd6c43ed5640ff3969540a429627ecc85e52d5e6eedb`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1910.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 59.45 | **99.17** | 75.0 / 98.9 / 123.7 | +0.0 MW | -100.0 MW |
| **QLD1** | 218.50 | **221.87** | 188.4 / 221.0 / 258.6 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **6.11** | -20.3 / -1.3 / 59.0 | -100.0 MW | -100.0 MW |
| **TAS1** | 0.01 | **7.41** | -5.1 / 3.4 / 34.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **3.28** | -3.2 / 2.0 / 14.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5866` (`v3`: 825 · `v4`: 1516 · `v5`: 3525)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,334,967.67` vs AEMO Baseline `A$1,944,566.80` (**+390,400.87**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,291,110.25` vs AEMO Baseline `A$1,903,567.59` (**+387,542.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,377.94` vs AEMO Baseline `A$66,988.84` (**-8,610.90**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,355,904.61` (`838.6 MWh`) vs AEMO Baseline `A$1,963,772.59` (`732.2 MWh`) (**+392,132.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.10 | 9.35 | -22.8% |
| QLD1 | 10.93 | 8.11 | -25.8% |
| SA1 | 27.14 | 21.95 | -19.1% |
| TAS1 | 20.01 | 13.71 | -31.5% |
| VIC1 | 23.44 | 16.83 | -28.2% |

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
