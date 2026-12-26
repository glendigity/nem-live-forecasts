# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T18:05:00+11:00`
- **Published (Sydney):** `2026-12-26T17:57:14.375538+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `2c26b375dfc5acc4d5d8d5a33f43e8bfaa0196b95a074a373533fbabe80cbb68`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1805.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 29.97 | **86.50** | 56.3 / 89.2 / 108.9 | +0.0 MW | -100.0 MW |
| **QLD1** | 25.13 | **78.03** | 51.2 / 78.7 / 102.0 | +0.0 MW | -100.0 MW |
| **SA1** | -12.68 | **-25.98** | -43.6 / -25.7 / -8.4 | -100.0 MW | -100.0 MW |
| **TAS1** | 90.08 | **-7.99** | -31.2 / -9.7 / 24.1 | +0.0 MW | +100.0 MW |
| **VIC1** | -0.56 | **2.62** | -4.4 / 2.2 / 10.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4761` (`v3`: 825 · `v4`: 1516 · `v5`: 2420)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,938,187.60` vs AEMO Baseline `A$1,617,893.37` (**+320,294.23**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,903,690.87` vs AEMO Baseline `A$1,584,712.00` (**+318,978.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,774.09` vs AEMO Baseline `A$54,956.23` (**-6,182.13**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,952,465.96` (`872.3 MWh`) vs AEMO Baseline `A$1,639,669.14` (`756.8 MWh`) (**+312,796.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.80 | 9.60 | -25.0% |
| QLD1 | 10.82 | 8.10 | -25.1% |
| SA1 | 29.29 | 24.32 | -17.0% |
| TAS1 | 19.76 | 13.55 | -31.4% |
| VIC1 | 23.67 | 16.98 | -28.3% |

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
