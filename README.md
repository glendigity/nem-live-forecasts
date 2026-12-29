# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T15:15:00+11:00`
- **Published (Sydney):** `2026-12-29T15:08:02.451837+11:00` (**`+118s`** before interval start)
- **SHA-256 Digest:** `1d246cd47ff802dec4c32e1b065aabf0e4d3a69d8eb0d4359adc060dfa31b698`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1515.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.12 | **90.78** | 79.5 / 89.9 / 105.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 72.18 | **85.58** | 73.5 / 83.7 / 104.2 | -100.0 MW | -100.0 MW |
| **SA1** | -75.01 | **-68.35** | -87.4 / -69.4 / -45.6 | -100.0 MW | -100.0 MW |
| **TAS1** | 50.10 | **19.62** | -7.7 / 16.8 / 56.4 | +0.0 MW | -58.8 MW |
| **VIC1** | 157.94 | **43.31** | 5.1 / 36.9 / 109.9 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5558` (`v3`: 825 · `v4`: 1516 · `v5`: 3217)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,216,426.35` vs AEMO Baseline `A$1,843,843.11` (**+372,583.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,175,563.34` vs AEMO Baseline `A$1,805,432.87` (**+370,130.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$53,813.54` vs AEMO Baseline `A$61,268.96` (**-7,455.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,223,641.47` (`461.2 MWh`) vs AEMO Baseline `A$1,854,427.44` (`461.5 MWh`) (**+369,214.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.17 | 9.26 | -23.9% |
| QLD1 | 10.43 | 7.88 | -24.4% |
| SA1 | 27.82 | 22.49 | -19.2% |
| TAS1 | 19.22 | 13.30 | -30.8% |
| VIC1 | 22.67 | 16.26 | -28.3% |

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
