# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T11:05:00+11:00`
- **Published (Sydney):** `2026-12-23T10:57:17.262643+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `c5467402e57c55bb07aee63bf0f179a1773f22a2ba8d13b1ed8e41fdfcbb44c8`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1105.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.52 | **72.07** | 61.2 / 71.1 / 86.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 50.87 | **50.34** | 41.5 / 50.0 / 60.4 | +0.0 MW | +0.0 MW |
| **SA1** | -15.42 | **-11.55** | -19.5 / -12.4 / -0.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 25.15 | **11.92** | -9.7 / 11.7 / 34.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 1.00 | **1.49** | -6.6 / 0.9 / 11.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3873` (`v3`: 825 · `v4`: 1516 · `v5`: 1532)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,823,137.74` vs AEMO Baseline `A$1,542,784.97` (**+280,352.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,793,640.92` vs AEMO Baseline `A$1,513,671.43` (**+279,969.50**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,349.49` vs AEMO Baseline `A$50,424.33` (**-6,074.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,841,658.67` (`442.7 MWh`) vs AEMO Baseline `A$1,555,007.80` (`165.2 MWh`) (**+286,650.88**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.75 | 10.01 | -27.2% |
| QLD1 | 11.81 | 8.77 | -25.7% |
| SA1 | 34.52 | 28.46 | -17.6% |
| TAS1 | 17.82 | 13.92 | -21.9% |
| VIC1 | 26.90 | 19.18 | -28.7% |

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
