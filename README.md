# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T16:20:00+11:00`
- **Published (Sydney):** `2026-12-11T16:12:08.180578+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `55b23d006671c8636e37063b82af49bdd8c7e976692152ee9f06e94c6acf2fac`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1620.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.92 | **81.09** | 65.1 / 79.7 / 102.0 | +0.0 MW | -100.0 MW |
| **QLD1** | 65.50 | **92.77** | 70.0 / 90.0 / 124.4 | +0.0 MW | -100.0 MW |
| **SA1** | 58.03 | **77.91** | 42.7 / 69.7 / 142.2 | -100.0 MW | -100.0 MW |
| **TAS1** | -46.36 | **-14.23** | -40.6 / -15.2 / 15.8 | -100.0 MW | -100.0 MW |
| **VIC1** | -44.35 | **-9.56** | -34.0 / -9.1 / 12.9 | -100.0 MW | -95.7 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `87`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$18,835.06` vs AEMO Baseline `A$23,433.42` (**-4,598.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$17,954.06` vs AEMO Baseline `A$22,409.14` (**-4,455.08**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,579.56` vs AEMO Baseline `A$1,592.61` (**-13.05**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$27,911.97` (`701.4 MWh`) vs AEMO Baseline `A$25,435.84` (`643.1 MWh`) (**+2,476.13**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 6.92 | 6.49 | -6.2% |
| QLD1 | 10.30 | 8.12 | -21.2% |
| SA1 | 7.73 | 7.97 | +3.0% |
| TAS1 | 19.78 | 12.74 | -35.6% |
| VIC1 | 51.31 | 31.36 | -38.9% |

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
