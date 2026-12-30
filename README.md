# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T19:40:00+11:00`
- **Published (Sydney):** `2026-12-30T19:32:15.871879+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `8644f2a372d047b6c6a6905ee46d15b870c9d31f493877932ec9d73dc4bf7909`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1940.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.92 | **100.36** | 84.2 / 100.0 / 117.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 173.97 | **179.70** | 161.4 / 179.2 / 199.8 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **51.31** | -3.1 / 47.9 / 113.7 | -100.0 MW | -100.0 MW |
| **TAS1** | 36.27 | **46.13** | 32.1 / 43.3 / 69.7 | -100.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **18.50** | 1.7 / 15.2 / 45.2 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5871` (`v3`: 825 · `v4`: 1516 · `v5`: 3530)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,341,953.51` vs AEMO Baseline `A$1,951,032.01` (**+390,921.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,298,036.29` vs AEMO Baseline `A$1,909,956.33` (**+388,079.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,410.72` vs AEMO Baseline `A$67,023.38` (**-8,612.66**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,358,560.94` (`826.9 MWh`) vs AEMO Baseline `A$1,965,550.50` (`719.1 MWh`) (**+393,010.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.14 | 9.35 | -23.0% |
| QLD1 | 10.94 | 8.12 | -25.8% |
| SA1 | 27.11 | 21.93 | -19.1% |
| TAS1 | 20.00 | 13.72 | -31.4% |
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
