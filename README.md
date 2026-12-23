# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T13:15:00+11:00`
- **Published (Sydney):** `2026-12-23T13:07:12.202726+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `d89605d7be197c2150e3343b8ff0026af904808be0e2846060061b39b5d03f32`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1315.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.99 | **77.62** | 62.8 / 75.6 / 99.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 54.74 | **51.34** | 42.2 / 51.5 / 60.0 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-9.86** | -15.3 / -9.6 / -5.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -0.59 | **-4.86** | -14.6 / -5.4 / 6.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -0.56 | **-3.15** | -9.1 / -2.9 / 1.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3901` (`v3`: 825 · `v4`: 1516 · `v5`: 1560)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,821,971.13` vs AEMO Baseline `A$1,535,896.62` (**+286,074.52**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,792,312.29` vs AEMO Baseline `A$1,506,624.74` (**+285,687.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,491.70` vs AEMO Baseline `A$50,567.11` (**-6,075.41**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,846,747.73` (`575.4 MWh`) vs AEMO Baseline `A$1,557,868.40` (`294.5 MWh`) (**+288,879.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.71 | 10.01 | -27.0% |
| QLD1 | 11.78 | 8.75 | -25.7% |
| SA1 | 34.29 | 28.28 | -17.5% |
| TAS1 | 17.77 | 13.88 | -21.9% |
| VIC1 | 26.72 | 19.06 | -28.7% |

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
