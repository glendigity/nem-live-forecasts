# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T12:00:00+11:00`
- **Published (Sydney):** `2026-12-17T11:52:11.020010+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `bebdf9d6a3e5e86f0097d4bdea0d3be341a6c3ce3cdf85d2362ff5bb25df0ba9`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1200.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 63.08 | **77.82** | 63.7 / 77.2 / 94.4 | -100.0 MW | +0.0 MW |
| **QLD1** | 55.05 | **71.92** | 56.8 / 70.6 / 91.7 | -100.0 MW | -100.0 MW |
| **SA1** | -6.00 | **-6.07** | -11.8 / -5.6 / -2.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -17.45 | **-13.71** | -23.8 / -16.8 / 8.0 | +0.0 MW | -56.1 MW |
| **VIC1** | -16.43 | **-15.92** | -23.5 / -15.3 / -10.3 | +0.0 MW | +0.0 MW |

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
