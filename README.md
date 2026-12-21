# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T16:05:00+11:00`
- **Published (Sydney):** `2026-12-21T15:57:44.876177+11:00` (**`+136s`** before interval start)
- **SHA-256 Digest:** `378c48bd94f05aeb3950925fe65e4a0f4df7185accd8f24fa30eaa06b71d9454`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1605.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 46.54 | **59.52** | 46.1 / 58.4 / 77.2 | +0.0 MW | -100.0 MW |
| **QLD1** | 39.85 | **60.09** | 43.9 / 57.8 / 84.0 | -17.6 MW | -100.0 MW |
| **SA1** | 60.67 | **116.14** | 70.3 / 106.3 / 192.1 | -100.0 MW | -100.0 MW |
| **TAS1** | 125.94 | **113.33** | 83.3 / 113.7 / 143.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 135.89 | **138.62** | 98.2 / 135.5 / 191.2 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3377` (`v3`: 825 · `v4`: 1516 · `v5`: 1036)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,361,457.07` vs AEMO Baseline `A$1,109,931.52` (**+251,525.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,336,998.98` vs AEMO Baseline `A$1,085,738.33` (**+251,260.65**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,614.34` vs AEMO Baseline `A$43,428.90` (**-5,814.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,398,896.33` (`818.0 MWh`) vs AEMO Baseline `A$1,132,166.18` (`593.2 MWh`) (**+266,730.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.76 | 10.64 | -28.0% |
| QLD1 | 12.79 | 9.39 | -26.6% |
| SA1 | 34.45 | 28.72 | -16.6% |
| TAS1 | 14.84 | 11.54 | -22.2% |
| VIC1 | 15.73 | 12.08 | -23.2% |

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
