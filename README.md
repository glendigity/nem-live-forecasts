# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T16:25:00+11:00`
- **Published (Sydney):** `2026-12-24T16:17:16.772454+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `32486e948cf8502037a1bb669928bd92e36ce49bdffd2ff20258bcb32dc5b1e1`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-1625.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 55.16 | **65.33** | 53.8 / 64.1 / 80.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 50.97 | **58.54** | 49.0 / 56.8 / 73.8 | +0.0 MW | -100.0 MW |
| **SA1** | -14.97 | **-14.47** | -22.8 / -14.1 / -7.3 | -100.0 MW | -100.0 MW |
| **TAS1** | -17.63 | **-40.74** | -65.3 / -39.4 / -19.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-33.90** | -49.4 / -32.2 / -23.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4215` (`v3`: 825 · `v4`: 1516 · `v5`: 1874)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,866,100.63` vs AEMO Baseline `A$1,573,334.84` (**+292,765.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,834,584.39` vs AEMO Baseline `A$1,542,610.81` (**+291,973.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,000.84` vs AEMO Baseline `A$52,142.59` (**-6,141.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,889,471.66` (`710.0 MWh`) vs AEMO Baseline `A$1,583,705.75` (`411.8 MWh`) (**+305,765.91**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.48 | 9.95 | -26.2% |
| QLD1 | 11.57 | 8.61 | -25.6% |
| SA1 | 32.42 | 26.84 | -17.2% |
| TAS1 | 19.41 | 13.71 | -29.3% |
| VIC1 | 25.20 | 18.10 | -28.2% |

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
