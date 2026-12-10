# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T13:10:00+11:00`
- **Published (Sydney):** `2026-12-10T13:02:07.277664+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `d442577be7577a5571877de94effde001bb34b912e558e145772e1d5915bfa2f`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 59.97 | **62.41** | 52.8 / 62.6 / 71.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 62.60 | **64.29** | 55.1 / 63.7 / 75.3 | +0.0 MW | +0.0 MW |
| **SA1** | -15.45 | **-14.37** | -25.2 / -13.9 / -5.2 | +0.0 MW | -100.0 MW |
| **TAS1** | -19.34 | **-17.20** | -24.3 / -17.7 / -8.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -18.62 | **-16.80** | -23.9 / -16.6 / -10.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `582`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$170,867.65` vs AEMO Baseline `A$161,815.87` (**+9,051.78**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$166,505.92` vs AEMO Baseline `A$158,168.60` (**+8,337.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$4,189.46` vs AEMO Baseline `A$4,751.45` (**-561.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$166,868.54` (`372.2 MWh`) vs AEMO Baseline `A$154,003.59` (`321.3 MWh`) (**+12,864.95**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.06 | 9.40 | -6.6% |
| QLD1 | 9.70 | 7.73 | -20.3% |
| SA1 | 29.55 | 18.42 | -37.7% |
| TAS1 | 11.68 | 9.16 | -21.6% |
| VIC1 | 11.34 | 9.63 | -15.1% |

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
