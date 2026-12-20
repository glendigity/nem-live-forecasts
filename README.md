# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T09:45:00+11:00`
- **Published (Sydney):** `2026-12-21T09:37:11.595864+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `4c8e37374ef856a1e04543d94839d6b1273cc6ddb1a10fa260683d784cd8eab9`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0945.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 18.73 | **21.62** | 15.1 / 21.0 / 30.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 16.98 | **18.05** | 12.0 / 17.7 / 25.3 | +0.0 MW | +0.0 MW |
| **SA1** | -4.61 | **-2.83** | -9.6 / -3.2 / 5.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 15.98 | **15.48** | 8.0 / 15.2 / 23.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **14.23** | 8.6 / 14.1 / 20.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3306` (`v3`: 825 · `v4`: 1516 · `v5`: 965)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,385,856.18` vs AEMO Baseline `A$1,132,067.76` (**+253,788.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,362,203.92` vs AEMO Baseline `A$1,108,574.16` (**+253,629.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,037.18` vs AEMO Baseline `A$42,838.18` (**-5,800.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,392,736.97` (`187.1 MWh`) vs AEMO Baseline `A$1,144,996.27` (`164.8 MWh`) (**+247,740.70**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.72 | 10.51 | -28.6% |
| QLD1 | 12.66 | 9.43 | -25.5% |
| SA1 | 34.49 | 28.99 | -16.0% |
| TAS1 | 14.89 | 11.61 | -22.0% |
| VIC1 | 15.80 | 12.16 | -23.0% |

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
