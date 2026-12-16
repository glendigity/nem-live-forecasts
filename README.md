# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T06:30:00+11:00`
- **Published (Sydney):** `2026-12-17T06:22:10.720863+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `2725442af9a4c04c32c272f67e25004e5f6cf994f822144fb17b5e2fe1014555`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0630.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 148.87 | **137.23** | 120.1 / 138.1 / 151.6 | +100.0 MW | +0.0 MW |
| **QLD1** | 129.92 | **126.01** | 111.0 / 126.4 / 139.3 | +100.0 MW | +100.0 MW |
| **SA1** | 101.02 | **98.94** | 81.0 / 99.3 / 115.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 66.46 | **63.26** | 52.5 / 64.1 / 71.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **17.15** | 9.6 / 16.6 / 26.1 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2151` (`v3`: 825 · `v4`: 1326)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,112,629.61` vs AEMO Baseline `A$907,849.29` (**+204,780.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,096,567.41` vs AEMO Baseline `A$891,486.02` (**+205,081.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$26,316.66` vs AEMO Baseline `A$30,898.48` (**-4,581.82**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,117,411.23` (`475.7 MWh`) vs AEMO Baseline `A$924,413.02` (`613.7 MWh`) (**+192,998.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.13 | 11.17 | -30.7% |
| QLD1 | 13.65 | 10.05 | -26.4% |
| SA1 | 47.82 | 40.25 | -15.8% |
| TAS1 | 14.66 | 12.19 | -16.8% |
| VIC1 | 16.81 | 13.48 | -19.8% |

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
