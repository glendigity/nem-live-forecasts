# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T21:25:00+11:00`
- **Published (Sydney):** `2026-12-18T21:17:09.751645+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `59e41e065ffda0b398069316e9e8c06ee9e6e673804eee07eb3022918c62c775`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-2125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 134.42 | **126.68** | 115.8 / 127.0 / 136.8 | +100.0 MW | +100.0 MW |
| **QLD1** | 125.81 | **128.24** | 118.3 / 127.9 / 139.0 | +0.0 MW | +0.0 MW |
| **SA1** | 91.82 | **90.85** | 79.2 / 90.9 / 101.9 | +100.0 MW | +0.0 MW |
| **TAS1** | 77.14 | **75.63** | 68.6 / 76.0 / 81.0 | +100.0 MW | +0.0 MW |
| **VIC1** | 40.00 | **39.10** | 33.8 / 39.0 / 44.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2607` (`v3`: 825 · `v4`: 1516 · `v5`: 266)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,210,341.29` vs AEMO Baseline `A$972,323.18` (**+238,018.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,191,200.22` vs AEMO Baseline `A$952,981.00` (**+238,219.22**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,278.61` vs AEMO Baseline `A$36,178.21` (**-4,899.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,213,597.97` (`525.8 MWh`) vs AEMO Baseline `A$993,796.01` (`673.0 MWh`) (**+219,801.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.40 | 11.45 | -30.2% |
| QLD1 | 14.55 | 10.59 | -27.2% |
| SA1 | 41.18 | 34.68 | -15.8% |
| TAS1 | 15.51 | 12.09 | -22.0% |
| VIC1 | 15.48 | 12.55 | -18.9% |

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
