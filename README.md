# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T20:55:00+11:00`
- **Published (Sydney):** `2026-12-18T20:47:09.916184+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `5606c4d70cc5a0b78107353343eeef7a6a263c4fbf92f9a29c1993e1fe42e8f0`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-2055.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.00 | **115.39** | 104.3 / 115.7 / 125.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 112.79 | **112.33** | 103.9 / 112.2 / 120.9 | +0.0 MW | +0.0 MW |
| **SA1** | 88.20 | **80.98** | 61.4 / 81.9 / 97.3 | +0.0 MW | +100.0 MW |
| **TAS1** | 72.73 | **58.20** | 40.2 / 59.6 / 71.5 | +0.0 MW | +100.0 MW |
| **VIC1** | 40.00 | **23.63** | 4.7 / 23.7 / 41.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2601` (`v3`: 825 · `v4`: 1516 · `v5`: 260)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,208,718.13` vs AEMO Baseline `A$971,038.66` (**+237,679.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,189,602.07` vs AEMO Baseline `A$951,713.16` (**+237,888.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,264.19` vs AEMO Baseline `A$36,160.91` (**-4,896.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,214,611.08` (`553.0 MWh`) vs AEMO Baseline `A$993,620.47` (`691.0 MWh`) (**+220,990.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.42 | 11.47 | -30.1% |
| QLD1 | 14.57 | 10.61 | -27.2% |
| SA1 | 41.23 | 34.74 | -15.7% |
| TAS1 | 15.50 | 12.10 | -22.0% |
| VIC1 | 15.48 | 12.57 | -18.8% |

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
