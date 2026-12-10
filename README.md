# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T05:10:00+11:00`
- **Published (Sydney):** `2026-12-11T05:02:07.744121+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `8123ba25d9af2c266336335f8f3c9b1443816c28ca201f06a616af20e672e082`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0510.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 181.56 | **172.37** | 148.9 / 173.3 / 194.0 | +0.0 MW | +100.0 MW |
| **QLD1** | 165.65 | **169.48** | 150.4 / 169.0 / 189.7 | +0.0 MW | +0.0 MW |
| **SA1** | 110.91 | **115.28** | 102.0 / 114.2 / 131.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.23 | **76.09** | 71.5 / 75.5 / 82.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 79.51 | **85.60** | 77.2 / 84.3 / 97.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `774`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$264,415.18` vs AEMO Baseline `A$197,160.01` (**+67,255.17**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$258,441.84` vs AEMO Baseline `A$192,152.45` (**+66,289.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,365.82` vs AEMO Baseline `A$7,047.49` (**-681.67**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$230,061.90` (`250.7 MWh`) vs AEMO Baseline `A$204,524.00` (`538.6 MWh`) (**+25,537.89**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.84 | 11.36 | -4.0% |
| QLD1 | 12.23 | 10.28 | -15.9% |
| SA1 | 25.84 | 16.64 | -35.6% |
| TAS1 | 11.88 | 9.56 | -19.6% |
| VIC1 | 13.32 | 10.60 | -20.4% |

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
