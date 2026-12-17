# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T12:05:00+11:00`
- **Published (Sydney):** `2026-12-17T11:57:30.089646+11:00` (**`+150s`** before interval start)
- **SHA-256 Digest:** `ae4eed28dfe02521922193ef2ea9c88d2d72967dabd2fece4b934e20ae75e0c7`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1205.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 56.38 | **77.62** | 59.5 / 76.8 / 98.4 | -100.0 MW | -100.0 MW |
| **QLD1** | 49.83 | **74.76** | 54.8 / 73.9 / 97.6 | -100.0 MW | -100.0 MW |
| **SA1** | -6.00 | **-6.55** | -12.9 / -6.1 / -1.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.03 | **15.71** | -45.3 / 21.9 / 63.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.01 | **-14.16** | -28.0 / -12.4 / -5.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2217` (`v3`: 825 · `v4`: 1392)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,137,086.13` vs AEMO Baseline `A$936,031.36` (**+201,054.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,120,552.04` vs AEMO Baseline `A$919,058.93` (**+201,493.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,288.19` vs AEMO Baseline `A$33,047.41` (**-4,759.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,130,242.13` (`197.9 MWh`) vs AEMO Baseline `A$930,973.81` (`270.7 MWh`) (**+199,268.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.12 | 11.16 | -30.7% |
| QLD1 | 13.72 | 10.13 | -26.2% |
| SA1 | 46.91 | 39.54 | -15.7% |
| TAS1 | 14.58 | 12.24 | -16.0% |
| VIC1 | 16.40 | 13.17 | -19.7% |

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
