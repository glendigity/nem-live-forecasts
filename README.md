# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T06:35:00+11:00`
- **Published (Sydney):** `2026-12-23T06:27:38.968941+11:00` (**`+142s`** before interval start)
- **SHA-256 Digest:** `92b8ffdd025968305a690bee74101bd752f8b9cf16a30e9455a1beba42c4cce1`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0635.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 92.10 | **84.63** | 74.9 / 85.0 / 93.2 | +0.0 MW | +100.0 MW |
| **QLD1** | 93.09 | **90.74** | 80.7 / 90.9 / 100.0 | +100.0 MW | +0.0 MW |
| **SA1** | 54.91 | **47.98** | 30.8 / 48.9 / 62.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 40.88 | **38.77** | 29.4 / 39.0 / 47.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 10.50 | **13.29** | 6.1 / 12.2 / 23.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3819` (`v3`: 825 · `v4`: 1516 · `v5`: 1478)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,672.13` vs AEMO Baseline `A$1,541,722.26` (**+292,949.87**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,805,829.75` vs AEMO Baseline `A$1,512,928.30` (**+292,901.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,012.04` vs AEMO Baseline `A$50,097.59` (**-6,085.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,816,892.54` (`20.4 MWh`) vs AEMO Baseline `A$1,533,516.07` (`60.4 MWh`) (**+283,376.47**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.83 | 10.04 | -27.4% |
| QLD1 | 11.87 | 8.81 | -25.8% |
| SA1 | 34.93 | 28.78 | -17.6% |
| TAS1 | 17.75 | 13.92 | -21.6% |
| VIC1 | 27.14 | 19.33 | -28.8% |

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
