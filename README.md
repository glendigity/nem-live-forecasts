# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T21:25:00+11:00`
- **Published (Sydney):** `2026-12-21T21:17:08.989080+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `c4892c0f29784913cdbc62da64c759a1958e9e41d724f1de0a1dbe9a121d5ae7`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-2125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 110.29 | **109.55** | 100.2 / 109.5 / 119.4 | +100.0 MW | +0.0 MW |
| **QLD1** | 93.83 | **99.12** | 91.6 / 98.8 / 107.7 | +0.0 MW | +0.0 MW |
| **SA1** | 190.00 | **164.40** | 108.9 / 163.7 / 223.2 | +100.0 MW | +100.0 MW |
| **TAS1** | 73.14 | **80.33** | 66.9 / 79.0 / 98.2 | +0.0 MW | -100.0 MW |
| **VIC1** | 2.02 | **119.95** | 42.3 / 119.6 / 188.0 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3440` (`v3`: 825 · `v4`: 1516 · `v5`: 1099)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,479,526.26` vs AEMO Baseline `A$1,233,023.01` (**+246,503.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,454,409.63` vs AEMO Baseline `A$1,208,100.87` (**+246,308.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,591.93` vs AEMO Baseline `A$44,535.55` (**-5,943.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,490,534.11` (`479.6 MWh`) vs AEMO Baseline `A$1,241,643.27` (`432.1 MWh`) (**+248,890.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.62 | 10.57 | -27.7% |
| QLD1 | 12.65 | 9.34 | -26.2% |
| SA1 | 34.69 | 28.61 | -17.5% |
| TAS1 | 16.49 | 12.65 | -23.3% |
| VIC1 | 17.82 | 13.20 | -25.9% |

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
