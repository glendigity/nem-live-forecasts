# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T14:20:00+11:00`
- **Published (Sydney):** `2026-12-12T14:12:09.439877+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `0baff647def6a700d991d1139ba6c964e87fa4aa0491ea3365c045adb063439c`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1420.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 64.08 | **74.75** | 59.0 / 74.3 / 92.3 | -100.0 MW | +0.0 MW |
| **QLD1** | 80.73 | **86.00** | 73.0 / 85.3 / 101.7 | +0.0 MW | +0.0 MW |
| **SA1** | 60.01 | **117.03** | 21.8 / 107.7 / 239.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.86 | **-7.96** | -11.9 / -8.0 / -3.9 | -100.0 MW | -100.0 MW |
| **VIC1** | -8.00 | **-8.60** | -15.5 / -8.1 / -3.5 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1163` (`v3`: 825 · `v4`: 338)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$410,877.39` vs AEMO Baseline `A$342,481.71` (**+68,395.69**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$401,452.14` vs AEMO Baseline `A$333,632.39` (**+67,819.75**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,218.91` vs AEMO Baseline `A$11,302.31` (**-1,083.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$406,839.19` (`530.1 MWh`) vs AEMO Baseline `A$329,018.66` (`426.4 MWh`) (**+77,820.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.24 | 11.40 | -13.9% |
| QLD1 | 14.11 | 10.95 | -22.4% |
| SA1 | 24.19 | 16.69 | -31.0% |
| TAS1 | 13.12 | 10.31 | -21.4% |
| VIC1 | 16.81 | 12.58 | -25.1% |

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
