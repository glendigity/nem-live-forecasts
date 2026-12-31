# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T20:20:00+11:00`
- **Published (Sydney):** `2026-12-31T20:12:12.579996+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `862804edbb16b5cf8d44a39e4007f2d6fa8784dd833e91f3a3aa6496ef0b875b`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-2020.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 101.00 | **95.77** | 87.6 / 96.2 / 102.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **111.86** | 99.8 / 111.5 / 124.9 | +0.0 MW | +0.0 MW |
| **SA1** | 66.53 | **65.76** | 55.5 / 66.0 / 74.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 48.29 | **50.57** | 42.7 / 50.2 / 59.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **23.39** | 11.4 / 20.7 / 43.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6151` (`v3`: 825 · `v4`: 1516 · `v5`: 3810)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,455,426.18` vs AEMO Baseline `A$2,039,951.91` (**+415,474.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,409,364.27` vs AEMO Baseline `A$1,996,791.72` (**+412,572.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,693.86` vs AEMO Baseline `A$70,551.73` (**-8,857.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,491,987.00` (`908.3 MWh`) vs AEMO Baseline `A$2,091,696.88` (`925.2 MWh`) (**+400,290.12**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.97 | 9.26 | -22.7% |
| QLD1 | 10.97 | 8.18 | -25.4% |
| SA1 | 26.76 | 21.77 | -18.7% |
| TAS1 | 19.64 | 13.66 | -30.5% |
| VIC1 | 22.83 | 16.41 | -28.1% |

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
