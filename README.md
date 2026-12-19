# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T11:40:00+11:00`
- **Published (Sydney):** `2026-12-19T11:32:11.588046+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `096ea2c92b4f729afa9b3565515e512f61948bde377b425a4ecf6f69333d607c`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.39 | **102.05** | 91.1 / 101.8 / 113.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 84.14 | **83.64** | 75.5 / 83.4 / 92.5 | +0.0 MW | +0.0 MW |
| **SA1** | -48.03 | **-45.52** | -62.6 / -45.6 / -28.2 | +0.0 MW | -100.0 MW |
| **TAS1** | -30.43 | **-29.98** | -40.4 / -30.7 / -17.2 | +0.0 MW | -100.0 MW |
| **VIC1** | -28.57 | **-26.86** | -33.3 / -27.0 / -20.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2774` (`v3`: 825 · `v4`: 1516 · `v5`: 433)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,250,126.05` vs AEMO Baseline `A$1,028,187.17` (**+221,938.87**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,230,132.25` vs AEMO Baseline `A$1,007,902.05` (**+222,230.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,025.37` vs AEMO Baseline `A$36,941.13` (**-4,915.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,252,436.89` (`169.5 MWh`) vs AEMO Baseline `A$1,033,629.90` (`151.9 MWh`) (**+218,806.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.10 | 11.27 | -30.0% |
| QLD1 | 13.99 | 10.24 | -26.7% |
| SA1 | 39.37 | 33.16 | -15.8% |
| TAS1 | 15.12 | 12.00 | -20.7% |
| VIC1 | 15.49 | 12.66 | -18.2% |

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
