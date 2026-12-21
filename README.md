# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T05:30:00+11:00`
- **Published (Sydney):** `2026-12-22T05:22:08.911263+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `e0afd3a9004a12e03ecdb0a30a9d4dd6d1760b89ffca44463851e3507563bfa1`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-0530.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.00 | **108.01** | 96.2 / 108.8 / 117.4 | +100.0 MW | +100.0 MW |
| **QLD1** | 101.49 | **99.88** | 90.9 / 100.1 / 107.9 | +100.0 MW | +100.0 MW |
| **SA1** | 52.67 | **51.23** | 42.0 / 51.2 / 60.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 17.49 | **21.62** | 13.4 / 20.2 / 34.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.41 | **17.95** | 10.7 / 17.1 / 27.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3535` (`v3`: 825 · `v4`: 1516 · `v5`: 1194)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,500,901.22` vs AEMO Baseline `A$1,243,340.85` (**+257,560.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,475,371.22` vs AEMO Baseline `A$1,217,953.90` (**+257,417.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,780.81` vs AEMO Baseline `A$44,778.40` (**-5,997.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,514,362.25` (`348.9 MWh`) vs AEMO Baseline `A$1,265,607.04` (`346.0 MWh`) (**+248,755.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.44 | 10.38 | -28.1% |
| QLD1 | 12.38 | 9.16 | -26.0% |
| SA1 | 34.03 | 28.03 | -17.6% |
| TAS1 | 16.27 | 12.49 | -23.2% |
| VIC1 | 17.74 | 13.09 | -26.2% |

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
