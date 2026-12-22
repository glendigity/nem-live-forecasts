# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T07:15:00+11:00`
- **Published (Sydney):** `2026-12-23T07:07:44.909025+11:00` (**`+136s`** before interval start)
- **SHA-256 Digest:** `dc8789166485b6d48bddcab2386bd2188981345057ba37d4e3ae13b7de515682`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0715.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 71.17 | **70.34** | 62.0 / 70.2 / 79.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 71.02 | **72.61** | 64.6 / 72.4 / 81.0 | +0.0 MW | +0.0 MW |
| **SA1** | 32.02 | **28.47** | 6.9 / 29.3 / 47.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 16.30 | **17.47** | 11.0 / 16.2 / 28.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.04 | **16.19** | 8.9 / 15.4 / 25.8 | +0.0 MW | +0.0 MW |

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
