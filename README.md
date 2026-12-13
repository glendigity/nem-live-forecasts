# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T08:25:00+11:00`
- **Published (Sydney):** `2026-12-14T08:17:07.952739+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `65142fc250880779eb3ce8f584daae81edb1204a2a5d456d4e514fa8e875a6a7`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0825.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 96.30 | **100.65** | 87.3 / 100.6 / 114.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 79.88 | **80.81** | 69.4 / 81.2 / 90.9 | +0.0 MW | +0.0 MW |
| **SA1** | 80.00 | **83.07** | 59.3 / 84.0 / 103.3 | +100.0 MW | +0.0 MW |
| **TAS1** | 73.16 | **73.96** | 68.9 / 73.7 / 80.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 77.92 | **72.59** | 48.2 / 74.3 / 91.3 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1656` (`v3`: 825 · `v4`: 831)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$632,770.64` vs AEMO Baseline `A$490,633.33` (**+142,137.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$620,052.41` vs AEMO Baseline `A$478,273.08` (**+141,779.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$18,660.46` vs AEMO Baseline `A$20,525.84` (**-1,865.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$604,602.45` (`87.9 MWh`) vs AEMO Baseline `A$472,000.55` (`169.7 MWh`) (**+132,601.90**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.95 | 11.13 | -20.2% |
| QLD1 | 14.29 | 10.69 | -25.2% |
| SA1 | 27.36 | 19.09 | -30.2% |
| TAS1 | 13.89 | 11.98 | -13.8% |
| VIC1 | 17.31 | 13.58 | -21.6% |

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
