# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T09:55:00+11:00`
- **Published (Sydney):** `2026-12-11T09:47:06.622718+11:00` (**`+174s`** before interval start)
- **SHA-256 Digest:** `0a184cb2b655acddc062a5a9f8581fae93a68b4e578e1ca14793ad4c16bcc1f2`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0955.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.15 | **81.28** | 70.5 / 81.6 / 91.4 | +0.0 MW | +100.0 MW |
| **QLD1** | 76.96 | **79.48** | 69.7 / 79.1 / 90.8 | +0.0 MW | +0.0 MW |
| **SA1** | -5.24 | **-5.24** | -11.1 / -4.9 / -0.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -8.42 | **-8.01** | -11.6 / -8.3 / -3.1 | -100.0 MW | -100.0 MW |
| **VIC1** | -8.00 | **-7.52** | -12.9 / -7.4 / -2.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `9`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$-1,685.50` vs AEMO Baseline `A$1,632.50` (**-3,318.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$-1,860.50` vs AEMO Baseline `A$1,432.50` (**-3,293.00**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$98.89` vs AEMO Baseline `A$90.49` (**+8.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$-297.86` (`393.8 MWh`) vs AEMO Baseline `A$281.36` (`400.1 MWh`) (**-579.22**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 4.98 | 5.42 | +8.8% |
| QLD1 | 8.24 | 6.63 | -19.6% |
| SA1 | 14.36 | 9.44 | -34.2% |
| TAS1 | 7.85 | 5.35 | -31.9% |
| VIC1 | 9.87 | 10.00 | +1.3% |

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
