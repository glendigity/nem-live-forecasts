# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T06:55:00+11:00`
- **Published (Sydney):** `2026-12-10T06:47:10.523682+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `c507d5a5141ae0abb486cb6f171a28c903bf59f5820c4341f0863731875a0f53`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0655.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **98.87** | 84.1 / 99.4 / 111.9 | +0.0 MW | +100.0 MW |
| **QLD1** | 104.41 | **99.92** | 84.3 / 100.2 / 114.0 | +0.0 MW | +0.0 MW |
| **SA1** | 47.90 | **53.85** | 40.9 / 52.7 / 69.6 | +100.0 MW | +100.0 MW |
| **TAS1** | 9.76 | **14.94** | 6.6 / 13.0 / 29.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 10.50 | **19.77** | 8.2 / 17.7 / 36.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `510`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$164,976.90` vs AEMO Baseline `A$125,551.50` (**+39,425.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$161,107.71` vs AEMO Baseline `A$122,313.51` (**+38,794.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,770.35` vs AEMO Baseline `A$4,346.87` (**-576.51**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$148,401.51` (`538.6 MWh`) vs AEMO Baseline `A$123,571.97` (`648.1 MWh`) (**+24,829.54**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.33 | 9.53 | -7.7% |
| QLD1 | 9.96 | 7.85 | -21.2% |
| SA1 | 17.69 | 12.14 | -31.4% |
| TAS1 | 11.73 | 9.50 | -19.0% |
| VIC1 | 12.25 | 10.33 | -15.7% |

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
