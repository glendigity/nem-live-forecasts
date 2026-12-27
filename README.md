# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T18:10:00+11:00`
- **Published (Sydney):** `2026-12-27T18:02:12.704843+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `816bcdb556f47c1b2883214ec83f2ad6bf3fb0179a8135bf81c220b19b4a502e`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-1810.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.78 | **95.37** | 86.7 / 95.5 / 103.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 92.77 | **103.09** | 93.5 / 102.3 / 115.5 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **5.85** | -12.9 / -0.0 / 44.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 16.31 | **21.77** | 9.2 / 19.1 / 43.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **24.40** | 10.4 / 21.6 / 47.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5037` (`v3`: 825 · `v4`: 1516 · `v5`: 2696)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,026,015.15` vs AEMO Baseline `A$1,680,788.17` (**+345,226.98**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,988,987.49` vs AEMO Baseline `A$1,645,500.26` (**+343,487.23**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,282.42` vs AEMO Baseline `A$56,759.34` (**-6,476.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,058,083.54` (`969.9 MWh`) vs AEMO Baseline `A$1,716,016.93` (`883.4 MWh`) (**+342,066.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.60 | 9.49 | -24.7% |
| QLD1 | 10.68 | 8.01 | -25.0% |
| SA1 | 28.17 | 23.36 | -17.1% |
| TAS1 | 19.14 | 13.27 | -30.7% |
| VIC1 | 22.79 | 16.41 | -28.0% |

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
