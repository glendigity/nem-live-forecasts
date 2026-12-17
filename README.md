# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T23:25:00+11:00`
- **Published (Sydney):** `2026-12-17T23:17:09.909750+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `e5ac89c4356317a320f9492c7c6e78a56f027a7dce1d68d0c5c6d3fee5f9d661`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-2325.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.62 | **128.37** | 114.2 / 128.1 / 143.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 125.56 | **127.47** | 115.1 / 127.0 / 141.1 | +0.0 MW | +0.0 MW |
| **SA1** | 103.76 | **100.41** | 83.3 / 101.0 / 115.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 86.91 | **82.68** | 73.1 / 83.2 / 90.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 56.01 | **47.47** | 28.6 / 46.7 / 68.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2351` (`v3`: 825 · `v4`: 1516 · `v5`: 10)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,167,144.33` vs AEMO Baseline `A$928,286.97` (**+238,857.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,149,682.63` vs AEMO Baseline `A$910,516.72` (**+239,165.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,118.62` vs AEMO Baseline `A$33,913.58` (**-4,794.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,151,348.62` (`277.3 MWh`) vs AEMO Baseline `A$946,429.43` (`521.3 MWh`) (**+204,919.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.68 | 11.43 | -31.5% |
| QLD1 | 14.70 | 10.72 | -27.1% |
| SA1 | 44.56 | 37.54 | -15.8% |
| TAS1 | 15.82 | 12.20 | -22.9% |
| VIC1 | 16.04 | 12.87 | -19.8% |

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
