# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T12:35:00+11:00`
- **Published (Sydney):** `2026-12-29T12:27:22.359943+11:00` (**`+158s`** before interval start)
- **SHA-256 Digest:** `793a84270fabb15ebe5ff4506f0a71794d9d3b1a1984011ffea3243bcb4e59da`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1235.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.61 | **75.45** | 65.1 / 74.9 / 87.8 | -100.0 MW | -100.0 MW |
| **QLD1** | 68.57 | **74.60** | 65.4 / 73.6 / 87.3 | -100.0 MW | -100.0 MW |
| **SA1** | -20.00 | **-19.74** | -25.0 / -19.7 / -14.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 50.09 | **60.52** | 44.1 / 56.4 / 91.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.38 | **-14.12** | -48.4 / -11.7 / 12.7 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5526` (`v3`: 825 · `v4`: 1516 · `v5`: 3185)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,201,332.73` vs AEMO Baseline `A$1,828,056.68` (**+373,276.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,160,926.09` vs AEMO Baseline `A$1,790,156.29` (**+370,769.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,629.98` vs AEMO Baseline `A$60,161.32` (**-7,531.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,208,622.52` (`374.9 MWh`) vs AEMO Baseline `A$1,833,147.46` (`280.7 MWh`) (**+375,475.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.20 | 9.27 | -24.0% |
| QLD1 | 10.42 | 7.88 | -24.4% |
| SA1 | 27.92 | 22.56 | -19.2% |
| TAS1 | 19.09 | 13.19 | -30.9% |
| VIC1 | 22.21 | 16.00 | -28.0% |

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
