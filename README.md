# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T11:50:00+11:00`
- **Published (Sydney):** `2026-12-26T11:42:39.770639+11:00` (**`+141s`** before interval start)
- **SHA-256 Digest:** `571c52336a4c9ea8eaa5c7c74bf79102042e1dad4e0f1611ae537d1592855967`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1150.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 8.00 | **9.16** | 3.5 / 8.9 / 15.6 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.56 | **-8.50** | -12.0 / -8.4 / -5.3 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-6.68** | -13.1 / -6.7 / -0.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 40.09 | **-5.87** | -23.7 / -5.9 / 13.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -20.00 | **-17.62** | -23.8 / -17.9 / -10.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4705` (`v3`: 825 · `v4`: 1516 · `v5`: 2364)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,933,099.27` vs AEMO Baseline `A$1,611,779.20` (**+321,320.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,899,165.28` vs AEMO Baseline `A$1,579,053.71` (**+320,111.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,376.64` vs AEMO Baseline `A$54,507.96` (**-6,131.32**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,947,541.93` (`487.2 MWh`) vs AEMO Baseline `A$1,633,561.67` (`420.1 MWh`) (**+313,980.26**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.90 | 9.65 | -25.2% |
| QLD1 | 10.91 | 8.14 | -25.4% |
| SA1 | 29.61 | 24.57 | -17.0% |
| TAS1 | 19.36 | 13.58 | -29.9% |
| VIC1 | 23.91 | 17.15 | -28.3% |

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
