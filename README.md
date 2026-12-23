# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T16:50:00+11:00`
- **Published (Sydney):** `2026-12-23T16:42:09.757227+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `6370e2d1f9701dd3f5ce9a2a31f3955d1b42874758906996ab9ab4cb74e67c33`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1650.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.98 | **90.73** | 70.1 / 90.7 / 111.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 57.21 | **82.51** | 61.7 / 80.9 / 108.0 | +0.0 MW | +0.0 MW |
| **SA1** | -37.91 | **-25.01** | -38.2 / -25.4 / -10.4 | -100.0 MW | -100.0 MW |
| **TAS1** | 25.15 | **21.61** | 10.0 / 22.4 / 30.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.62 | **-7.08** | -13.4 / -6.9 / -1.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3941` (`v3`: 825 · `v4`: 1516 · `v5`: 1600)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,822,947.49` vs AEMO Baseline `A$1,532,212.66` (**+290,734.82**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,793,067.57` vs AEMO Baseline `A$1,502,549.12` (**+290,518.44**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,664.64` vs AEMO Baseline `A$50,746.97` (**-6,082.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,840,780.74` (`612.0 MWh`) vs AEMO Baseline `A$1,554,760.85` (`538.5 MWh`) (**+286,019.90**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.72 | 10.05 | -26.7% |
| QLD1 | 11.77 | 8.77 | -25.5% |
| SA1 | 33.99 | 28.04 | -17.5% |
| TAS1 | 17.92 | 13.85 | -22.7% |
| VIC1 | 26.52 | 18.94 | -28.6% |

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
