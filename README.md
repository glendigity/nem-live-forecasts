# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T19:45:00+11:00`
- **Published (Sydney):** `2026-12-24T19:37:12.073526+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `ca6fa11cb0ec5c4bab77bc47af7d01bc5cfe64694107876288110ae2bbf6972e`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-1945.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 68.81 | **67.86** | 61.6 / 67.7 / 74.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 70.00 | **74.92** | 68.1 / 74.5 / 83.0 | +100.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-1.12** | -15.7 / -2.4 / 18.0 | -100.0 MW | -100.0 MW |
| **TAS1** | -8.55 | **-8.90** | -15.2 / -9.4 / -0.8 | +0.0 MW | -100.0 MW |
| **VIC1** | -8.01 | **-7.58** | -12.8 / -7.9 / -1.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4254` (`v3`: 825 · `v4`: 1516 · `v5`: 1913)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,874,359.00` vs AEMO Baseline `A$1,576,566.24` (**+297,792.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,842,539.06` vs AEMO Baseline `A$1,545,599.57` (**+296,939.49**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,215.57` vs AEMO Baseline `A$52,366.00` (**-6,150.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,891,137.39` (`789.4 MWh`) vs AEMO Baseline `A$1,588,130.56` (`604.5 MWh`) (**+303,006.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.44 | 9.92 | -26.2% |
| QLD1 | 11.57 | 8.59 | -25.7% |
| SA1 | 32.16 | 26.63 | -17.2% |
| TAS1 | 19.47 | 13.82 | -29.0% |
| VIC1 | 25.20 | 18.10 | -28.2% |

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
