# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T18:40:00+11:00`
- **Published (Sydney):** `2026-12-26T18:32:11.481368+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `8f0f282964e0ea374e7dca3e010a775f64f623ae6a4929c910166054f18f48df`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1840.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.81 | **75.42** | 63.1 / 75.6 / 87.8 | +0.0 MW | -100.0 MW |
| **QLD1** | 62.53 | **80.03** | 66.5 / 79.6 / 95.1 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **9.08** | -12.7 / 5.0 / 44.6 | -100.0 MW | +0.0 MW |
| **TAS1** | 15.13 | **27.45** | 10.3 / 24.1 / 55.9 | +0.0 MW | -100.0 MW |
| **VIC1** | 13.65 | **26.20** | 10.3 / 24.3 / 48.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4773` (`v3`: 825 · `v4`: 1516 · `v5`: 2432)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,938,581.66` vs AEMO Baseline `A$1,617,173.80` (**+321,407.87**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,903,926.11` vs AEMO Baseline `A$1,583,825.76` (**+320,100.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,985.36` vs AEMO Baseline `A$55,170.42` (**-6,185.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,975,425.49` (`951.8 MWh`) vs AEMO Baseline `A$1,657,327.22` (`860.3 MWh`) (**+318,098.27**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.85 | 9.63 | -25.1% |
| QLD1 | 10.86 | 8.13 | -25.2% |
| SA1 | 29.24 | 24.28 | -17.0% |
| TAS1 | 19.75 | 13.55 | -31.4% |
| VIC1 | 23.62 | 16.95 | -28.2% |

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
