# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T12:25:00+11:00`
- **Published (Sydney):** `2026-12-17T12:17:10.641108+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `0c162b0a7486913c3a07db85538c65f186be1635ee5965b8eead8797e9e1429a`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1225.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.52 | **83.31** | 70.4 / 82.8 / 98.3 | +0.0 MW | -100.0 MW |
| **QLD1** | 61.05 | **75.56** | 63.3 / 74.4 / 91.8 | +0.0 MW | +0.0 MW |
| **SA1** | -4.44 | **-5.25** | -11.7 / -4.6 / -1.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-12.08** | -22.9 / -11.6 / -2.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -20.00 | **-20.19** | -27.8 / -19.6 / -14.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2223` (`v3`: 825 · `v4`: 1398)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,137,137.34` vs AEMO Baseline `A$936,242.71` (**+200,894.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,120,594.92` vs AEMO Baseline `A$919,248.94` (**+201,345.98**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,310.20` vs AEMO Baseline `A$33,068.24` (**-4,758.03**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,132,420.87` (`205.6 MWh`) vs AEMO Baseline `A$933,516.84` (`290.4 MWh`) (**+198,904.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.13 | 11.16 | -30.8% |
| QLD1 | 13.77 | 10.16 | -26.3% |
| SA1 | 46.78 | 39.43 | -15.7% |
| TAS1 | 14.59 | 12.23 | -16.2% |
| VIC1 | 16.37 | 13.15 | -19.7% |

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
