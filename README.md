# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T07:40:00+11:00`
- **Published (Sydney):** `2026-12-19T07:32:11.768322+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `fc9bf13038c8be175f278dc29b7c04d85b1c658bc995d2be0d9651f6b2896f06`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0740.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **98.47** | 81.8 / 98.8 / 114.3 | +0.0 MW | +100.0 MW |
| **QLD1** | 72.73 | **68.74** | 54.4 / 69.2 / 81.6 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-21.76** | -57.6 / -17.0 / -0.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -54.79 | **-37.51** | -62.9 / -38.3 / -10.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -60.00 | **-37.89** | -75.6 / -36.6 / -4.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2723` (`v3`: 825 · `v4`: 1516 · `v5`: 382)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,244,045.33` vs AEMO Baseline `A$1,020,160.59` (**+223,884.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,224,326.54` vs AEMO Baseline `A$1,000,199.86` (**+224,126.68**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,574.15` vs AEMO Baseline `A$36,563.76` (**-4,989.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,238,294.07` (`49.7 MWh`) vs AEMO Baseline `A$1,019,773.01` (`68.9 MWh`) (**+218,521.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.14 | 11.20 | -30.6% |
| QLD1 | 14.10 | 10.31 | -26.9% |
| SA1 | 39.97 | 33.59 | -15.9% |
| TAS1 | 15.20 | 11.92 | -21.6% |
| VIC1 | 15.58 | 12.60 | -19.1% |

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
