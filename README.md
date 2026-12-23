# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T16:35:00+11:00`
- **Published (Sydney):** `2026-12-23T16:27:12.405650+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `92a7a396e73d74c21eec1276f82017f08877d5c6ff9b224e490e9def276a4a1c`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1635.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.58 | **67.52** | 45.6 / 66.2 / 93.6 | +0.0 MW | -100.0 MW |
| **QLD1** | 43.49 | **61.48** | 43.6 / 59.3 / 86.0 | -100.0 MW | -100.0 MW |
| **SA1** | -8.00 | **-10.88** | -17.5 / -10.1 / -7.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -4.92 | **4.31** | -8.5 / 0.4 / 29.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.62 | **-5.84** | -10.5 / -6.0 / -0.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3935` (`v3`: 825 · `v4`: 1516 · `v5`: 1594)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,822,631.94` vs AEMO Baseline `A$1,532,070.87` (**+290,561.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,792,828.49` vs AEMO Baseline `A$1,502,482.33` (**+290,346.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,622.22` vs AEMO Baseline `A$50,702.77` (**-6,080.55**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,847,009.58` (`574.9 MWh`) vs AEMO Baseline `A$1,557,975.74` (`486.1 MWh`) (**+289,033.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.67 | 10.01 | -26.8% |
| QLD1 | 11.74 | 8.74 | -25.5% |
| SA1 | 34.02 | 28.06 | -17.5% |
| TAS1 | 17.91 | 13.84 | -22.7% |
| VIC1 | 26.54 | 18.94 | -28.6% |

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
