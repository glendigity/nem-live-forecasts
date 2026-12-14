# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T12:40:00+11:00`
- **Published (Sydney):** `2026-12-14T12:32:32.853994+11:00` (**`+148s`** before interval start)
- **SHA-256 Digest:** `f906195292bf73b0b6f9dac0afb03dfacbde08e9f6e023f5b843dce6fb0ca40b`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1240.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -23.83 | **27.69** | -8.8 / 27.7 / 62.1 | -100.0 MW | -100.0 MW |
| **QLD1** | -19.89 | **29.96** | -4.0 / 29.7 / 63.5 | -100.0 MW | -100.0 MW |
| **SA1** | 75.01 | **65.83** | 31.6 / 68.3 / 93.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 40.05 | **0.81** | -21.3 / 0.5 / 25.2 | -3.2 MW | +0.0 MW |
| **VIC1** | -7.48 | **-7.43** | -15.2 / -7.2 / -0.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1707` (`v3`: 825 · `v4`: 882)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$627,815.32` vs AEMO Baseline `A$496,769.87` (**+131,045.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$614,657.69` vs AEMO Baseline `A$483,893.98` (**+130,763.71**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,161.79` vs AEMO Baseline `A$21,897.56` (**-1,735.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$611,494.13` (`330.4 MWh`) vs AEMO Baseline `A$479,129.86` (`229.1 MWh`) (**+132,364.26**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.78 | 10.98 | -20.3% |
| QLD1 | 14.15 | 10.68 | -24.6% |
| SA1 | 27.02 | 18.83 | -30.3% |
| TAS1 | 14.32 | 12.09 | -15.6% |
| VIC1 | 17.23 | 13.49 | -21.7% |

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
