# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T23:20:00+11:00`
- **Published (Sydney):** `2026-12-14T23:12:11.007366+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `d0be58bb0c1fbf316e4b61608f184bdad6d454c017e65888ea395a1ad7cac6fd`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-2320.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.79 | **136.00** | 126.9 / 136.0 / 145.2 | +0.0 MW | +100.0 MW |
| **QLD1** | 116.49 | **121.79** | 114.3 / 121.5 / 130.1 | +0.0 MW | +0.0 MW |
| **SA1** | 119.88 | **122.26** | 113.3 / 122.0 / 132.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 99.51 | **100.11** | 94.6 / 100.1 / 105.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 111.65 | **111.79** | 104.4 / 111.8 / 119.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1829` (`v3`: 825 · `v4`: 1004)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$622,921.39` vs AEMO Baseline `A$442,560.99` (**+180,360.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$608,915.24` vs AEMO Baseline `A$428,513.37` (**+180,401.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,465.16` vs AEMO Baseline `A$23,302.33` (**-1,837.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$644,848.59` (`632.7 MWh`) vs AEMO Baseline `A$481,894.94` (`784.4 MWh`) (**+162,953.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.55 | 11.97 | -31.8% |
| QLD1 | 14.70 | 10.79 | -26.6% |
| SA1 | 26.82 | 18.92 | -29.4% |
| TAS1 | 14.67 | 11.90 | -18.9% |
| VIC1 | 16.82 | 13.20 | -21.5% |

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
