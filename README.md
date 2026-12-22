# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T03:25:00+11:00`
- **Published (Sydney):** `2026-12-23T03:17:10.493639+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `319c2d6cc9b2024b007e6fc37d270b6de14b164f8a4586881eed5909df2a9351`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0325.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **101.18** | 93.3 / 101.1 / 109.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 98.57 | **101.37** | 94.3 / 101.0 / 109.6 | +0.0 MW | +0.0 MW |
| **SA1** | 83.92 | **79.46** | 62.2 / 80.6 / 93.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 89.95 | **85.83** | 77.4 / 86.3 / 92.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 94.12 | **90.17** | 79.8 / 90.3 / 99.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3785` (`v3`: 825 · `v4`: 1516 · `v5`: 1444)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,833,672.61` vs AEMO Baseline `A$1,539,106.02` (**+294,566.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,804,875.23` vs AEMO Baseline `A$1,510,447.70` (**+294,427.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,506.26` vs AEMO Baseline `A$49,544.40` (**-6,038.14**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,812,081.10` (`35.7 MWh`) vs AEMO Baseline `A$1,529,522.93` (`107.1 MWh`) (**+282,558.17**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.91 | 10.10 | -27.4% |
| QLD1 | 11.93 | 8.86 | -25.7% |
| SA1 | 35.18 | 28.96 | -17.7% |
| TAS1 | 17.88 | 14.00 | -21.7% |
| VIC1 | 27.35 | 19.46 | -28.8% |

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
