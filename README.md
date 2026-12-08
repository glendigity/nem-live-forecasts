# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T14:15:00+11:00`
- **Published (Sydney):** `2026-12-08T14:07:50.553627+11:00` (**`+130s`** before interval start)
- **SHA-256 Digest:** `229fbc1b605da71362238575482977437a59025bb8822afa8bb26b48dd4baed4`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1415.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -5.83 | **-1.24** | -7.8 / -1.7 / 6.9 | +0.0 MW | +0.0 MW |
| **QLD1** | -5.53 | **-4.57** | -9.6 / -4.7 / 0.8 | +0.0 MW | +0.0 MW |
| **SA1** | -4.32 | **-5.31** | -17.7 / -4.1 / 3.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.16 | **29.09** | -13.3 / 21.1 / 95.9 | +0.0 MW | +100.0 MW |
| **VIC1** | -346.22 | **-59.09** | -122.3 / -53.0 / -23.2 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `29`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$6,638.73` vs AEMO Baseline `A$4,456.93` (**+2,181.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$6,300.51` vs AEMO Baseline `A$4,015.45` (**+2,285.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$148.02` vs AEMO Baseline `A$146.14` (**+1.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$6,448.53` (`289.8 MWh`) vs AEMO Baseline `A$4,161.59` (`418.0 MWh`) (**+2,286.94**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.68 | 11.42 | -10.0% |
| QLD1 | 6.67 | 5.37 | -19.5% |
| SA1 | 7.01 | 3.97 | -43.3% |
| TAS1 | 37.42 | 10.37 | -72.3% |
| VIC1 | 16.63 | 6.80 | -59.1% |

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
