# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T10:35:00+11:00`
- **Published (Sydney):** `2026-12-09T10:28:37.702320+11:00` (**`+83s`** before interval start)
- **SHA-256 Digest:** `f7b6b16f3de4a3927fd8e6d8963f74e7ce02c2f69db6e8d641ad611d01e036bd`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1035.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 11.02 | **25.91** | 12.2 / 24.1 / 46.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 9.80 | **24.55** | 7.9 / 21.7 / 51.0 | +0.0 MW | +0.0 MW |
| **SA1** | -52.00 | **-25.51** | -56.5 / -23.6 / 0.3 | +0.0 MW | -100.0 MW |
| **TAS1** | 2.09 | **3.04** | -0.3 / 3.1 / 6.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -59.03 | **-52.91** | -63.6 / -53.0 / -41.7 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `266`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$78,443.34` vs AEMO Baseline `A$54,923.62` (**+23,519.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$76,215.08` vs AEMO Baseline `A$53,044.16` (**+23,170.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,258.81` vs AEMO Baseline `A$2,604.79` (**-345.98**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$75,765.97` (`160.3 MWh`) vs AEMO Baseline `A$52,427.34` (`298.6 MWh`) (**+23,338.63**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.54 | 9.31 | -11.6% |
| QLD1 | 8.28 | 7.00 | -15.4% |
| SA1 | 8.37 | 6.28 | -25.0% |
| TAS1 | 15.85 | 11.21 | -29.3% |
| VIC1 | 15.61 | 10.69 | -31.5% |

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
