# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T21:50:00+11:00`
- **Published (Sydney):** `2026-12-19T21:42:27.042085+11:00` (**`+153s`** before interval start)
- **SHA-256 Digest:** `fdb02213de581c2cde02b9806ccb5fdbc36ae564566bfdc4795f55d800affd17`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-2150.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 108.04 | **96.36** | 85.5 / 97.1 / 105.3 | +0.0 MW | +100.0 MW |
| **QLD1** | 93.09 | **90.84** | 82.7 / 91.0 / 98.3 | +0.0 MW | +0.0 MW |
| **SA1** | 78.81 | **74.18** | 62.8 / 74.9 / 83.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 51.71 | **49.53** | 41.8 / 49.7 / 56.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **19.60** | 9.8 / 18.4 / 32.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2889` (`v3`: 825 · `v4`: 1516 · `v5`: 548)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,271,097.27` vs AEMO Baseline `A$1,037,267.35` (**+233,829.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,250,253.21` vs AEMO Baseline `A$1,016,127.29` (**+234,125.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,920.04` vs AEMO Baseline `A$37,879.37` (**-4,959.32**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,292,490.83` (`702.6 MWh`) vs AEMO Baseline `A$1,074,800.38` (`856.5 MWh`) (**+217,690.45**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.79 | 11.18 | -29.2% |
| QLD1 | 13.70 | 10.11 | -26.2% |
| SA1 | 38.16 | 32.19 | -15.7% |
| TAS1 | 14.88 | 11.87 | -20.2% |
| VIC1 | 15.17 | 12.49 | -17.7% |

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
