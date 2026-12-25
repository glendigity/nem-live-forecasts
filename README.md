# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T02:55:00+11:00`
- **Published (Sydney):** `2026-12-26T02:47:17.639232+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `8df2789fe6846c6ec3195ff6c0f9f4376b2cdf41d82ca9af18ea378f4ba72887`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0255.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 74.01 | **77.62** | 70.6 / 77.3 / 85.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 72.91 | **79.81** | 72.7 / 79.3 / 88.3 | +0.0 MW | +0.0 MW |
| **SA1** | 26.95 | **28.20** | 22.0 / 27.9 / 35.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.06 | **43.99** | 14.8 / 45.5 / 70.6 | +0.0 MW | +100.0 MW |
| **VIC1** | -0.10 | **-0.61** | -4.4 / -0.5 / 2.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4607` (`v3`: 825 · `v4`: 1516 · `v5`: 2266)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,908,623.27` vs AEMO Baseline `A$1,599,680.99` (**+308,942.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,875,402.85` vs AEMO Baseline `A$1,567,463.84` (**+307,939.01**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,061.38` vs AEMO Baseline `A$54,187.78` (**-6,126.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,936,844.69` (`859.9 MWh`) vs AEMO Baseline `A$1,629,060.00` (`754.1 MWh`) (**+307,784.69**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.02 | 9.73 | -25.3% |
| QLD1 | 11.03 | 8.23 | -25.4% |
| SA1 | 30.13 | 25.01 | -17.0% |
| TAS1 | 19.19 | 13.62 | -29.0% |
| VIC1 | 24.34 | 17.43 | -28.4% |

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
