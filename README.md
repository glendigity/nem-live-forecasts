# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T05:40:00+11:00`
- **Published (Sydney):** `2026-12-25T05:32:45.232451+11:00` (**`+135s`** before interval start)
- **SHA-256 Digest:** `7f76acbba6cd3a44328dd28f326029376348d2227c88688618098f07484e38d4`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0540.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 64.97 | **57.81** | 48.9 / 58.2 / 65.7 | +100.0 MW | +100.0 MW |
| **QLD1** | 62.19 | **57.84** | 48.6 / 58.3 / 65.8 | +100.0 MW | +0.0 MW |
| **SA1** | 30.60 | **27.78** | 20.1 / 28.0 / 34.6 | +100.0 MW | +100.0 MW |
| **TAS1** | 15.93 | **14.31** | 7.2 / 14.3 / 21.2 | +0.0 MW | +100.0 MW |
| **VIC1** | 15.00 | **16.10** | 8.5 / 15.5 / 25.5 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4369` (`v3`: 825 · `v4`: 1516 · `v5`: 2028)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,887,610.56` vs AEMO Baseline `A$1,580,470.68` (**+307,139.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,855,355.82` vs AEMO Baseline `A$1,549,263.33` (**+306,092.49**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,598.93` vs AEMO Baseline `A$52,750.20` (**-6,151.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,895,158.84` (`421.0 MWh`) vs AEMO Baseline `A$1,595,431.02` (`508.7 MWh`) (**+299,727.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.21 | 9.76 | -26.1% |
| QLD1 | 11.40 | 8.47 | -25.7% |
| SA1 | 31.48 | 26.07 | -17.2% |
| TAS1 | 19.19 | 13.66 | -28.8% |
| VIC1 | 24.74 | 17.80 | -28.0% |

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
