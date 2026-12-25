# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T03:20:00+11:00`
- **Published (Sydney):** `2026-12-26T03:12:10.839010+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `e8bbb29b85ecbc3f0fed020e3139d9d60e73bf467fa85cf31289f33f666a1e13`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0320.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 74.01 | **76.37** | 65.2 / 76.1 / 88.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 71.52 | **80.01** | 68.7 / 79.3 / 93.3 | +0.0 MW | +0.0 MW |
| **SA1** | 27.42 | **29.66** | 20.4 / 29.0 / 41.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.06 | **-10.58** | -32.2 / -12.3 / 19.8 | +0.0 MW | +100.0 MW |
| **VIC1** | 0.01 | **-0.43** | -4.3 / -0.5 / 3.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4612` (`v3`: 825 · `v4`: 1516 · `v5`: 2271)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,910,193.36` vs AEMO Baseline `A$1,601,167.84` (**+309,025.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,876,947.94` vs AEMO Baseline `A$1,568,917.35` (**+308,030.59**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,068.66` vs AEMO Baseline `A$54,195.04` (**-6,126.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,942,206.19` (`832.7 MWh`) vs AEMO Baseline `A$1,632,010.04` (`718.0 MWh`) (**+310,196.16**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.01 | 9.72 | -25.3% |
| QLD1 | 11.02 | 8.22 | -25.4% |
| SA1 | 30.10 | 24.99 | -17.0% |
| TAS1 | 19.20 | 13.64 | -29.0% |
| VIC1 | 24.32 | 17.42 | -28.4% |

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
