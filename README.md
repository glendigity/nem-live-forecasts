# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T17:35:00+11:00`
- **Published (Sydney):** `2026-12-08T17:28:02.785391+11:00` (**`+118s`** before interval start)
- **SHA-256 Digest:** `9560dd915b4ddf37b162f0e3764bc5601837b5133d8ca2467994bd952b174e3a`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1735.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 52.59 | **54.73** | 37.9 / 54.5 / 72.4 | +0.0 MW | +100.0 MW |
| **QLD1** | 50.50 | **54.48** | 38.7 / 53.6 / 73.3 | +0.0 MW | +100.0 MW |
| **SA1** | -6.00 | **-4.46** | -8.8 / -4.8 / 1.0 | -100.0 MW | -100.0 MW |
| **TAS1** | -5.24 | **0.93** | -8.2 / -2.2 / 21.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -5.00 | **-4.83** | -9.8 / -4.7 / -0.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `65`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$23,910.33` vs AEMO Baseline `A$17,214.36` (**+6,695.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$22,941.13` vs AEMO Baseline `A$16,304.12` (**+6,637.00**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$892.27` vs AEMO Baseline `A$929.32` (**-37.05**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$23,833.40` (`804.7 MWh`) vs AEMO Baseline `A$17,233.44` (`800.0 MWh`) (**+6,599.96**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.03 | 9.22 | +2.1% |
| QLD1 | 5.26 | 5.22 | -0.8% |
| SA1 | 4.78 | 3.33 | -30.3% |
| TAS1 | 39.93 | 22.61 | -43.4% |
| VIC1 | 31.37 | 19.61 | -37.5% |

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
