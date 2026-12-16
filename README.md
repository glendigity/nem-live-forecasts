# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-16T23:55:00+11:00`
- **Published (Sydney):** `2026-12-16T23:47:10.491200+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `90bf25c2538aaeaba8318ee51e925df86a4b89a1387235bb326e6b67158ddaad`
- **DigiCert Timestamp Proof:** `receipts/20261216/seal-20261216-2355.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 157.01 | **134.47** | 118.1 / 135.0 / 149.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 141.44 | **132.09** | 117.0 / 132.3 / 146.7 | +0.0 MW | +0.0 MW |
| **SA1** | 153.63 | **151.04** | 126.1 / 149.6 / 180.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 85.17 | **85.85** | 80.9 / 85.6 / 91.6 | +0.0 MW | -100.0 MW |
| **VIC1** | 94.25 | **96.63** | 86.0 / 95.8 / 110.0 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-16 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2076` (`v3`: 825 · `v4`: 1251)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,113,566.65` vs AEMO Baseline `A$922,325.36` (**+191,241.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,097,812.59` vs AEMO Baseline `A$906,485.85` (**+191,326.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$25,791.50` vs AEMO Baseline `A$30,343.64` (**-4,552.13**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,105,924.44` (`375.1 MWh`) vs AEMO Baseline `A$918,026.29` (`362.5 MWh`) (**+187,898.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.39 | 11.36 | -30.7% |
| QLD1 | 13.94 | 10.23 | -26.6% |
| SA1 | 49.19 | 41.45 | -15.7% |
| TAS1 | 14.94 | 12.37 | -17.2% |
| VIC1 | 16.94 | 13.48 | -20.4% |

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
