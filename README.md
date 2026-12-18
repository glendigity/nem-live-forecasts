# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T03:35:00+11:00`
- **Published (Sydney):** `2026-12-19T03:27:12.923918+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `e8b6960e6bd1be2d99a2c84ed504a0dbcfc3475918fedf37b9086c5d61783814`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0335.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.71 | **116.59** | 105.6 / 117.1 / 126.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **104.40** | 96.6 / 104.3 / 112.2 | +0.0 MW | +0.0 MW |
| **SA1** | 91.27 | **85.75** | 70.2 / 86.5 / 98.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 85.20 | **71.53** | 48.7 / 73.8 / 86.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 61.74 | **51.16** | 32.8 / 52.0 / 66.9 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2676` (`v3`: 825 · `v4`: 1516 · `v5`: 335)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,242,357.81` vs AEMO Baseline `A$1,009,584.42` (**+232,773.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,222,700.68` vs AEMO Baseline `A$989,803.50` (**+232,897.18**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,495.05` vs AEMO Baseline `A$36,451.58` (**-4,956.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,222,773.28` (`66.4 MWh`) vs AEMO Baseline `A$1,003,831.31` (`213.8 MWh`) (**+218,941.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.26 | 11.32 | -30.4% |
| QLD1 | 14.30 | 10.44 | -27.0% |
| SA1 | 40.56 | 34.01 | -16.1% |
| TAS1 | 15.37 | 11.99 | -22.0% |
| VIC1 | 15.54 | 12.52 | -19.4% |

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
