# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T23:55:00+11:00`
- **Published (Sydney):** `2026-12-19T23:47:09.068453+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `7ceac4c8e330c41312affa94eb4f4a2f645f83d44fa61b10a148b6d9b2ae9995`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-2355.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 88.91 | **85.06** | 77.7 / 85.2 / 92.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.08 | **80.61** | 74.5 / 80.5 / 87.2 | +0.0 MW | +0.0 MW |
| **SA1** | 70.44 | **67.23** | 56.8 / 67.7 / 75.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 55.61 | **54.12** | 44.2 / 54.2 / 63.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 35.96 | **36.59** | 22.6 / 35.3 / 54.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2913` (`v3`: 825 · `v4`: 1516 · `v5`: 572)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,276,304.33` vs AEMO Baseline `A$1,037,267.35` (**+239,036.99**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,255,368.61` vs AEMO Baseline `A$1,016,127.29` (**+239,241.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,979.81` vs AEMO Baseline `A$37,957.84` (**-4,978.03**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,292,897.74` (`603.1 MWh`) vs AEMO Baseline `A$1,077,068.00` (`856.5 MWh`) (**+215,829.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.73 | 11.13 | -29.2% |
| QLD1 | 13.62 | 10.06 | -26.2% |
| SA1 | 37.92 | 31.96 | -15.7% |
| TAS1 | 14.85 | 11.80 | -20.5% |
| VIC1 | 15.18 | 12.42 | -18.2% |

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
