# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T06:25:00+11:00`
- **Published (Sydney):** `2026-12-20T06:17:08.512606+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `67e775e9010b394e9c46990dc567e8faa1754e34ad2386a63c1af33b55cc8077`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0625.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 85.80 | **78.79** | 70.1 / 79.4 / 85.7 | +100.0 MW | +100.0 MW |
| **QLD1** | 75.83 | **74.08** | 65.9 / 74.4 / 81.0 | +85.0 MW | +100.0 MW |
| **SA1** | 70.44 | **67.56** | 58.5 / 68.1 / 74.6 | +100.0 MW | +100.0 MW |
| **TAS1** | 79.88 | **75.37** | 65.7 / 76.1 / 82.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 75.45 | **70.40** | 61.6 / 71.0 / 76.9 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2983` (`v3`: 825 · `v4`: 1516 · `v5`: 642)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,301,645.01` vs AEMO Baseline `A$1,060,383.38` (**+241,261.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,280,263.45` vs AEMO Baseline `A$1,038,876.66` (**+241,386.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,273.42` vs AEMO Baseline `A$38,406.53` (**-5,133.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,287,622.15` (`169.7 MWh`) vs AEMO Baseline `A$1,076,659.34` (`492.2 MWh`) (**+210,962.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.47 | 10.95 | -29.3% |
| QLD1 | 13.36 | 9.88 | -26.1% |
| SA1 | 37.17 | 31.35 | -15.7% |
| TAS1 | 14.68 | 11.67 | -20.5% |
| VIC1 | 15.18 | 12.36 | -18.5% |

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
