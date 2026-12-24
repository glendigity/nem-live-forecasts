# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T10:20:00+11:00`
- **Published (Sydney):** `2026-12-25T10:13:13.240392+11:00` (**`+107s`** before interval start)
- **SHA-256 Digest:** `4ea4b9ed90cd8901c4e466ed525954e98c25cd83e7828099d955ff0fee04ec9d`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1020.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.41 | **34.98** | 23.8 / 32.5 / 54.1 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.55 | **-8.87** | -12.7 / -8.7 / -5.5 | +0.0 MW | +0.0 MW |
| **SA1** | -9.14 | **-14.44** | -28.4 / -12.9 / -5.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -70.30 | **-83.01** | -114.3 / -80.5 / -59.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -66.00 | **-94.93** | -141.1 / -90.6 / -60.8 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4420` (`v3`: 825 · `v4`: 1516 · `v5`: 2079)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,898,279.81` vs AEMO Baseline `A$1,587,861.45` (**+310,418.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,865,616.74` vs AEMO Baseline `A$1,556,162.43` (**+309,454.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,879.49` vs AEMO Baseline `A$53,004.54` (**-6,125.05**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,912,817.23` (`463.1 MWh`) vs AEMO Baseline `A$1,609,083.62` (`376.7 MWh`) (**+303,733.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.18 | 9.78 | -25.8% |
| QLD1 | 11.34 | 8.43 | -25.6% |
| SA1 | 31.19 | 25.84 | -17.1% |
| TAS1 | 19.20 | 13.69 | -28.7% |
| VIC1 | 24.75 | 17.78 | -28.2% |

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
