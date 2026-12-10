# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T13:25:00+11:00`
- **Published (Sydney):** `2026-12-10T13:17:08.015530+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `d6b507f53fcecafd9c7164c04e8a3c427fa5d64beaa7e08c7217783ee365dac2`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1325.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 42.91 | **52.34** | 41.8 / 51.7 / 64.8 | +0.0 MW | -100.0 MW |
| **QLD1** | 44.15 | **57.64** | 44.2 / 55.3 / 78.9 | +0.0 MW | -100.0 MW |
| **SA1** | -9.14 | **-9.01** | -19.0 / -8.3 / -1.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-15.79** | -30.6 / -14.7 / -4.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -18.62 | **-19.92** | -30.5 / -18.9 / -12.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `588`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$166,962.05` vs AEMO Baseline `A$160,555.56` (**+6,406.48**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$162,525.32` vs AEMO Baseline `A$156,866.63` (**+5,658.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$4,241.17` vs AEMO Baseline `A$4,802.93` (**-561.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$166,770.61` (`441.4 MWh`) vs AEMO Baseline `A$153,673.40` (`359.7 MWh`) (**+13,097.21**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.03 | 9.41 | -6.2% |
| QLD1 | 9.67 | 7.72 | -20.1% |
| SA1 | 29.27 | 18.26 | -37.6% |
| TAS1 | 11.58 | 9.09 | -21.5% |
| VIC1 | 11.26 | 9.56 | -15.1% |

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
