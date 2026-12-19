# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T18:10:00+11:00`
- **Published (Sydney):** `2026-12-19T18:02:12.376731+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `9a2ec343801e522c4de037ded41a698e40a554809cc9238294c9911075791dbb`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1810.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.99 | **78.40** | 66.1 / 77.5 / 93.4 | +0.0 MW | -100.0 MW |
| **QLD1** | 66.27 | **80.75** | 69.7 / 79.6 / 95.1 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-7.98** | -13.1 / -7.8 / -3.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -8.56 | **-10.43** | -16.0 / -10.2 / -5.9 | -100.0 MW | -100.0 MW |
| **VIC1** | -8.01 | **-11.67** | -17.6 / -11.1 / -7.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2847` (`v3`: 825 · `v4`: 1516 · `v5`: 506)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,264,152.15` vs AEMO Baseline `A$1,036,809.56` (**+227,342.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,243,541.42` vs AEMO Baseline `A$1,015,840.84` (**+227,700.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,749.12` vs AEMO Baseline `A$37,706.35` (**-4,957.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,280,351.64` (`704.8 MWh`) vs AEMO Baseline `A$1,062,645.58` (`782.1 MWh`) (**+217,706.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.93 | 11.28 | -29.2% |
| QLD1 | 13.84 | 10.20 | -26.3% |
| SA1 | 38.61 | 32.59 | -15.6% |
| TAS1 | 14.98 | 11.94 | -20.3% |
| VIC1 | 15.28 | 12.56 | -17.8% |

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
