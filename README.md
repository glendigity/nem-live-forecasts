# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T16:25:00+11:00`
- **Published (Sydney):** `2026-12-08T16:18:06.399872+11:00` (**`+114s`** before interval start)
- **SHA-256 Digest:** `e52d99eef808be4dd003416c042deee97d45aec916802459c0d3af2f7e168402`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1625.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -18.51 | **-11.28** | -17.9 / -12.8 / 0.7 | +0.0 MW | -100.0 MW |
| **QLD1** | -18.47 | **-13.14** | -18.9 / -15.2 / -0.0 | -100.0 MW | -100.0 MW |
| **SA1** | -4.32 | **-3.09** | -8.6 / -3.0 / 2.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-14.09** | -30.6 / -13.1 / -0.4 | -100.0 MW | +0.0 MW |
| **VIC1** | -16.46 | **-17.63** | -26.7 / -16.9 / -10.9 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `53`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$16,580.77` vs AEMO Baseline `A$13,025.82` (**+3,554.95**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$15,859.21` vs AEMO Baseline `A$12,298.91` (**+3,560.30**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$432.79` vs AEMO Baseline `A$436.98` (**-4.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$16,292.00` (`576.3 MWh`) vs AEMO Baseline `A$12,735.89` (`631.0 MWh`) (**+3,556.11**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.75 | 8.91 | +1.8% |
| QLD1 | 4.16 | 3.79 | -8.8% |
| SA1 | 5.25 | 3.49 | -33.4% |
| TAS1 | 38.33 | 19.10 | -50.2% |
| VIC1 | 26.10 | 12.91 | -50.5% |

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
