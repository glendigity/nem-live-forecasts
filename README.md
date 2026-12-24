# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T01:45:00+11:00`
- **Published (Sydney):** `2026-12-25T01:37:17.264240+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `e2b8955042c75b8c332c2a59b54512c59e8d0e4393fe96fc747a2b92ba5435a8`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0145.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.12 | **73.27** | 65.6 / 73.5 / 80.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 74.04 | **72.14** | 65.4 / 72.3 / 78.4 | +0.0 MW | +0.0 MW |
| **SA1** | 37.78 | **41.44** | 30.1 / 41.1 / 53.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 17.11 | **25.83** | 9.6 / 24.9 / 45.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **25.62** | 11.6 / 24.6 / 42.5 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4323` (`v3`: 825 · `v4`: 1516 · `v5`: 1982)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,885,841.97` vs AEMO Baseline `A$1,579,680.90` (**+306,161.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,853,728.90` vs AEMO Baseline `A$1,548,590.21` (**+305,138.68**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,438.51` vs AEMO Baseline `A$52,589.42` (**-6,150.91**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,898,012.49` (`541.2 MWh`) vs AEMO Baseline `A$1,597,696.25` (`601.8 MWh`) (**+300,316.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.29 | 9.82 | -26.1% |
| QLD1 | 11.47 | 8.51 | -25.8% |
| SA1 | 31.74 | 26.28 | -17.2% |
| TAS1 | 19.27 | 13.71 | -28.8% |
| VIC1 | 24.88 | 17.90 | -28.1% |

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
