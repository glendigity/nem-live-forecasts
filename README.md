# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T10:55:00+11:00`
- **Published (Sydney):** `2026-12-31T10:47:08.607222+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `892da8b035f5d5dc1db7c8cfb7d5d9a2fb0b732eb06b6422578a3b177bc6bd3b`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1055.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.15 | **89.33** | 77.7 / 88.1 / 105.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 42.31 | **44.75** | 35.9 / 43.7 / 57.1 | +0.0 MW | +0.0 MW |
| **SA1** | -167.68 | **-68.92** | -151.2 / -60.4 / -12.5 | +0.0 MW | -100.0 MW |
| **TAS1** | 22.24 | **15.76** | -0.0 / 15.7 / 32.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 20.88 | **15.99** | 5.4 / 15.8 / 27.2 | +55.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6051` (`v3`: 825 · `v4`: 1516 · `v5`: 3710)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,402,824.12` vs AEMO Baseline `A$2,013,012.92` (**+389,811.20**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,357,719.83` vs AEMO Baseline `A$1,970,938.04` (**+386,781.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,002.65` vs AEMO Baseline `A$69,808.60` (**-8,805.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,428,479.26` (`463.5 MWh`) vs AEMO Baseline `A$2,033,082.68` (`170.4 MWh`) (**+395,396.58**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.03 | 9.24 | -23.2% |
| QLD1 | 10.93 | 8.12 | -25.7% |
| SA1 | 26.71 | 21.60 | -19.1% |
| TAS1 | 19.79 | 13.64 | -31.1% |
| VIC1 | 23.05 | 16.55 | -28.2% |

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
