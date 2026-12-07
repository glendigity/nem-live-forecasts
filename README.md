# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T10:30:00+11:00`
- **Published (Sydney):** `2026-12-08T10:22:10.417475+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `8cd55be99ac495c1427d858f082900d1599b3deeed162d01f446f0ca5f363acf`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 39.01 | **23.52** | 6.6 / 23.8 / 40.3 | +0.0 MW | +100.0 MW |
| **QLD1** | 0.01 | **2.68** | -1.1 / 2.0 / 9.0 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-6.43** | -13.9 / -6.4 / 0.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 72.71 | **18.01** | -13.7 / 11.8 / 71.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -18.62 | **-5.72** | -17.7 / -6.7 / 9.5 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `15`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$6,689.71` vs AEMO Baseline `A$4,511.65` (**+2,178.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$6,401.49` vs AEMO Baseline `A$4,170.16` (**+2,231.32**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$5,263.68` (`293.9 MWh`) vs AEMO Baseline `A$2,785.15` (`392.7 MWh`) (**+2,478.54**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.99 | 11.21 | +24.7% |
| QLD1 | 8.84 | 6.56 | -25.8% |
| SA1 | 10.00 | 5.40 | -46.0% |
| TAS1 | 36.09 | 10.26 | -71.6% |
| VIC1 | 8.10 | 4.45 | -45.0% |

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
