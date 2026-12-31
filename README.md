# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T17:30:00+11:00`
- **Published (Sydney):** `2026-12-31T17:22:41.626528+11:00` (**`+139s`** before interval start)
- **SHA-256 Digest:** `40e99b71744b736e7730c840f59d9e3ba2b8af108a6f74f341c19aaf8e689372`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1730.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.93 | **114.60** | 102.3 / 114.8 / 125.9 | +100.0 MW | +0.0 MW |
| **QLD1** | 117.40 | **127.46** | 113.4 / 126.3 / 145.3 | +100.0 MW | +0.0 MW |
| **SA1** | -55.50 | **-50.55** | -78.5 / -49.0 / -26.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -56.90 | **-23.00** | -61.1 / -22.6 / 15.1 | +0.0 MW | -100.0 MW |
| **VIC1** | -60.00 | **-28.04** | -58.1 / -28.8 / 4.9 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6118` (`v3`: 825 · `v4`: 1516 · `v5`: 3777)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,441,473.86` vs AEMO Baseline `A$2,038,690.40` (**+402,783.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,395,701.44` vs AEMO Baseline `A$1,995,709.16` (**+399,992.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,531.49` vs AEMO Baseline `A$70,380.57` (**-8,849.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,474,831.49` (`858.8 MWh`) vs AEMO Baseline `A$2,077,283.56` (`860.5 MWh`) (**+397,547.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.96 | 9.24 | -22.8% |
| QLD1 | 10.98 | 8.18 | -25.5% |
| SA1 | 26.76 | 21.78 | -18.6% |
| TAS1 | 19.70 | 13.66 | -30.6% |
| VIC1 | 22.90 | 16.45 | -28.2% |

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
