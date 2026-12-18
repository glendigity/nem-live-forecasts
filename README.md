# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T09:10:00+11:00`
- **Published (Sydney):** `2026-12-19T09:02:09.401244+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `a2d100bc593b205ef61a7756f76dc41fcd8658673218d5eb0f83e062a0136224`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0910.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **115.55** | 99.5 / 115.7 / 131.6 | +100.0 MW | +100.0 MW |
| **QLD1** | 72.50 | **67.87** | 58.4 / 68.2 / 76.2 | +0.0 MW | +0.0 MW |
| **SA1** | -15.42 | **-17.18** | -24.9 / -16.4 / -12.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -47.11 | **-30.94** | -52.3 / -32.1 / -5.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-28.31** | -52.2 / -27.4 / -7.1 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2745` (`v3`: 825 · `v4`: 1516 · `v5`: 404)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,242,287.27` vs AEMO Baseline `A$1,019,483.00` (**+222,804.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,222,468.48` vs AEMO Baseline `A$999,405.60` (**+223,062.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,723.58` vs AEMO Baseline `A$36,724.24` (**-5,000.66**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,246,256.65` (`141.9 MWh`) vs AEMO Baseline `A$1,026,508.95` (`126.3 MWh`) (**+219,747.71**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.12 | 11.21 | -30.5% |
| QLD1 | 14.06 | 10.28 | -26.9% |
| SA1 | 39.68 | 33.39 | -15.9% |
| TAS1 | 15.17 | 11.90 | -21.5% |
| VIC1 | 15.56 | 12.58 | -19.1% |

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
