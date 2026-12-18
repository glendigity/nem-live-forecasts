# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T04:55:00+11:00`
- **Published (Sydney):** `2026-12-19T04:47:11.429784+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `a5c9328d444ab24d694bed690642d6327ebdacac5104faae3eb68da1d462ba01`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0455.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.01 | **112.70** | 101.1 / 113.3 / 122.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **101.91** | 93.5 / 101.9 / 110.0 | +85.0 MW | +0.0 MW |
| **SA1** | 86.22 | **79.72** | 66.2 / 80.3 / 90.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.15 | **65.63** | 48.1 / 66.6 / 79.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 40.76 | **38.00** | 22.4 / 37.8 / 54.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2694` (`v3`: 825 · `v4`: 1516 · `v5`: 353)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,243,057.54` vs AEMO Baseline `A$1,016,918.71` (**+226,138.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,223,377.91` vs AEMO Baseline `A$997,037.98` (**+226,339.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,503.65` vs AEMO Baseline `A$36,499.97` (**-4,996.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,218,359.84` (`58.8 MWh`) vs AEMO Baseline `A$1,001,140.13` (`105.5 MWh`) (**+217,219.71**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.21 | 11.26 | -30.5% |
| QLD1 | 14.21 | 10.38 | -27.0% |
| SA1 | 40.33 | 33.85 | -16.1% |
| TAS1 | 15.32 | 11.97 | -21.9% |
| VIC1 | 15.57 | 12.54 | -19.5% |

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
