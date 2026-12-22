# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T07:30:00+11:00`
- **Published (Sydney):** `2026-12-23T07:22:17.309095+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `2b1374e79caea0ac140a7252d932a32f9a95282cfcf3bc5fa08d438a793d8674`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0730.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.99 | **66.47** | 53.9 / 66.1 / 80.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 61.37 | **62.59** | 50.9 / 62.5 / 74.7 | +0.0 MW | +0.0 MW |
| **SA1** | 41.19 | **23.80** | -12.6 / 24.5 / 59.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 34.99 | **32.76** | 18.6 / 32.3 / 48.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **15.27** | 9.0 / 14.8 / 23.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3831` (`v3`: 825 · `v4`: 1516 · `v5`: 1490)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,832,752.38` vs AEMO Baseline `A$1,542,599.56` (**+290,152.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,803,825.61` vs AEMO Baseline `A$1,513,763.94` (**+290,061.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,107.33` vs AEMO Baseline `A$50,197.38` (**-6,090.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,831,087.93` (`79.3 MWh`) vs AEMO Baseline `A$1,547,080.90` (`65.3 MWh`) (**+284,007.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.81 | 10.02 | -27.4% |
| QLD1 | 11.85 | 8.80 | -25.8% |
| SA1 | 34.84 | 28.71 | -17.6% |
| TAS1 | 17.72 | 13.90 | -21.6% |
| VIC1 | 27.08 | 19.29 | -28.8% |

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
