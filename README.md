# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T07:10:00+11:00`
- **Published (Sydney):** `2026-12-09T07:02:11.049827+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `0c1b3d404cbcaed75125f161a9ac7db04886453bd29e2a909701879fdf1ce059`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0710.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 64.02 | **55.22** | 40.4 / 55.8 / 68.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 63.30 | **57.49** | 46.1 / 58.2 / 66.7 | +0.0 MW | +0.0 MW |
| **SA1** | 59.55 | **42.89** | 19.9 / 42.0 / 67.7 | +100.0 MW | +100.0 MW |
| **TAS1** | 73.14 | **60.79** | 39.9 / 62.0 / 77.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 57.44 | **40.75** | 24.3 / 39.9 / 59.1 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `230`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$71,690.92` vs AEMO Baseline `A$48,127.73` (**+23,563.19**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$69,678.95` vs AEMO Baseline `A$46,492.49` (**+23,186.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,049.93` vs AEMO Baseline `A$2,343.86` (**-293.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$56,244.38` (`244.4 MWh`) vs AEMO Baseline `A$46,063.65` (`431.7 MWh`) (**+10,180.73**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.23 | 8.33 | -9.8% |
| QLD1 | 7.46 | 6.54 | -12.3% |
| SA1 | 8.53 | 5.78 | -32.2% |
| TAS1 | 17.54 | 11.63 | -33.7% |
| VIC1 | 16.79 | 11.24 | -33.0% |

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
