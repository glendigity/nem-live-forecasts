# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T17:35:00+11:00`
- **Published (Sydney):** `2026-12-22T17:27:55.588996+11:00` (**`+125s`** before interval start)
- **SHA-256 Digest:** `0688886f63181f6061c7402a6ab59381e9e71fd2b4287c04b1e8b8c1fd3e8891`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1735.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 90.47 | **109.87** | 93.3 / 109.2 / 129.3 | +0.0 MW | -100.0 MW |
| **QLD1** | 76.00 | **98.67** | 82.7 / 97.8 / 117.8 | +0.0 MW | -100.0 MW |
| **SA1** | -178.98 | **-63.26** | -140.6 / -68.7 / 23.3 | -100.0 MW | -100.0 MW |
| **TAS1** | 73.18 | **113.81** | 69.1 / 104.4 / 192.0 | +0.0 MW | -100.0 MW |
| **VIC1** | 0.64 | **138.77** | 16.9 / 111.4 / 329.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3669` (`v3`: 825 · `v4`: 1516 · `v5`: 1328)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,601,317.55` vs AEMO Baseline `A$1,324,095.17` (**+277,222.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,574,118.51` vs AEMO Baseline `A$1,296,856.02` (**+277,262.49**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$41,316.59` vs AEMO Baseline `A$47,304.33` (**-5,987.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,666,182.62` (`752.3 MWh`) vs AEMO Baseline `A$1,401,314.02` (`726.8 MWh`) (**+264,868.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.15 | 10.24 | -27.6% |
| QLD1 | 12.09 | 8.98 | -25.7% |
| SA1 | 35.24 | 29.10 | -17.4% |
| TAS1 | 16.93 | 13.10 | -22.6% |
| VIC1 | 21.25 | 15.75 | -25.9% |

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
