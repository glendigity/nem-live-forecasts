# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T05:35:00+11:00`
- **Published (Sydney):** `2026-12-20T05:27:08.811884+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `b996fb0924c3956f1d68d346c0f562d9c8c4dcc9faffe1328ca515a320c75a8b`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0535.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 88.00 | **82.34** | 75.3 / 82.7 / 88.2 | +0.0 MW | +100.0 MW |
| **QLD1** | 75.83 | **76.04** | 70.2 / 76.1 / 81.6 | +0.0 MW | +0.0 MW |
| **SA1** | 70.98 | **68.01** | 59.3 / 68.3 / 75.5 | +100.0 MW | +100.0 MW |
| **TAS1** | 80.56 | **76.72** | 68.4 / 77.3 / 83.0 | +0.0 MW | +100.0 MW |
| **VIC1** | 76.33 | **71.89** | 63.5 / 72.3 / 78.8 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2977` (`v3`: 825 · `v4`: 1516 · `v5`: 636)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,298,394.17` vs AEMO Baseline `A$1,055,162.12` (**+243,232.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,277,062.61` vs AEMO Baseline `A$1,033,730.39` (**+243,332.22**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,215.42` vs AEMO Baseline `A$38,346.20` (**-5,130.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,289,549.35` (`224.0 MWh`) vs AEMO Baseline `A$1,077,504.29` (`573.5 MWh`) (**+212,045.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.49 | 10.96 | -29.3% |
| QLD1 | 13.38 | 9.89 | -26.1% |
| SA1 | 37.23 | 31.39 | -15.7% |
| TAS1 | 14.69 | 11.68 | -20.5% |
| VIC1 | 15.20 | 12.37 | -18.6% |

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
