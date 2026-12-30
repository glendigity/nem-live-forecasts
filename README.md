# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T09:30:00+11:00`
- **Published (Sydney):** `2026-12-31T09:22:28.556199+11:00` (**`+152s`** before interval start)
- **SHA-256 Digest:** `c3af9a4849676b73bb753f9c97679f912a69b97d1dbf9d36d1e2d77703174658`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0930.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.15 | **85.77** | 75.9 / 85.2 / 97.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 56.65 | **56.94** | 48.8 / 56.6 / 66.5 | +0.0 MW | +0.0 MW |
| **SA1** | -15.42 | **-14.03** | -21.9 / -14.3 / -5.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -4.64 | **0.40** | -11.1 / -1.6 / 19.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -5.00 | **0.59** | -6.5 / -0.5 / 11.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6035` (`v3`: 825 · `v4`: 1516 · `v5`: 3694)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,404,610.22` vs AEMO Baseline `A$2,009,061.65` (**+395,548.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,359,680.94` vs AEMO Baseline `A$1,967,095.10` (**+392,585.83**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,879.66` vs AEMO Baseline `A$69,689.23` (**-8,809.57**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,427,896.62` (`335.6 MWh`) vs AEMO Baseline `A$2,029,156.37` (`103.9 MWh`) (**+398,740.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.04 | 9.24 | -23.2% |
| QLD1 | 10.95 | 8.13 | -25.7% |
| SA1 | 26.74 | 21.64 | -19.1% |
| TAS1 | 19.76 | 13.58 | -31.2% |
| VIC1 | 23.08 | 16.58 | -28.2% |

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
