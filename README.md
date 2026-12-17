# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T10:10:00+11:00`
- **Published (Sydney):** `2026-12-18T10:02:10.220962+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `b2539e6ff91362fdb014e42e89654d4fa8265bb48c23f2873f4e38bdf059b246`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1010.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.27 | **87.38** | 76.9 / 86.5 / 100.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.96 | **77.26** | 69.6 / 76.8 / 86.3 | +0.0 MW | +0.0 MW |
| **SA1** | -78.01 | **-63.38** | -81.1 / -64.3 / -42.8 | +0.0 MW | -100.0 MW |
| **TAS1** | -47.39 | **-29.80** | -55.2 / -29.1 / -5.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-29.08** | -49.7 / -28.5 / -9.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2473` (`v3`: 825 · `v4`: 1516 · `v5`: 132)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,174,493.39` vs AEMO Baseline `A$953,376.00` (**+221,117.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,156,345.63` vs AEMO Baseline `A$934,955.76` (**+221,389.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,022.96` vs AEMO Baseline `A$34,903.22` (**-4,880.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,177,397.65` (`101.7 MWh`) vs AEMO Baseline `A$960,400.13` (`117.3 MWh`) (**+216,997.51**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.45 | 11.30 | -31.3% |
| QLD1 | 14.34 | 10.54 | -26.5% |
| SA1 | 43.01 | 36.18 | -15.9% |
| TAS1 | 15.60 | 12.05 | -22.8% |
| VIC1 | 15.85 | 12.73 | -19.7% |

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
