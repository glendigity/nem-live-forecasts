# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T11:55:00+11:00`
- **Published (Sydney):** `2026-12-21T11:47:54.613245+11:00` (**`+126s`** before interval start)
- **SHA-256 Digest:** `e46942caacc4b860aae04ed19b95fbad01bf65d9e781359ffefe4e8d4bc2eec3`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1155.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 51.00 | **43.63** | 29.0 / 44.7 / 55.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 0.02 | **14.04** | 3.2 / 12.4 / 29.5 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **-4.82** | -12.0 / -4.9 / 2.2 | -100.0 MW | -100.0 MW |
| **TAS1** | -5.82 | **7.53** | -2.7 / 4.6 / 27.3 | +0.0 MW | -100.0 MW |
| **VIC1** | -5.45 | **3.85** | -3.7 / 2.6 / 15.2 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3330` (`v3`: 825 · `v4`: 1516 · `v5`: 989)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,385,792.25` vs AEMO Baseline `A$1,132,404.70` (**+253,387.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,362,017.49` vs AEMO Baseline `A$1,108,796.92` (**+253,220.57**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,128.73` vs AEMO Baseline `A$42,938.89` (**-5,810.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,398,332.75` (`271.6 MWh`) vs AEMO Baseline `A$1,150,548.92` (`191.4 MWh`) (**+247,783.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.80 | 10.62 | -28.2% |
| QLD1 | 12.65 | 9.39 | -25.8% |
| SA1 | 34.35 | 28.88 | -15.9% |
| TAS1 | 14.83 | 11.56 | -22.0% |
| VIC1 | 15.73 | 12.10 | -23.1% |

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
