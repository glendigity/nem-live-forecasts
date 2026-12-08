# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T06:55:00+11:00`
- **Published (Sydney):** `2026-12-09T06:47:09.763499+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `5650c3b70d6663149905d262579f0575c450c62d16ed4d527f593ecf43ac6bf4`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0655.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.12 | **72.15** | 59.4 / 72.4 / 84.2 | +100.0 MW | +100.0 MW |
| **QLD1** | 78.51 | **75.50** | 65.2 / 75.7 / 84.9 | +100.0 MW | +0.0 MW |
| **SA1** | 73.30 | **66.22** | 50.3 / 66.3 / 81.0 | +100.0 MW | +100.0 MW |
| **TAS1** | 71.12 | **68.92** | 59.4 / 69.6 / 76.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 72.77 | **65.56** | 52.7 / 65.5 / 77.9 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `224`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$63,562.33` vs AEMO Baseline `A$44,089.37` (**+19,472.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$61,692.03` vs AEMO Baseline `A$42,529.12` (**+19,162.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,037.92` vs AEMO Baseline `A$2,326.36` (**-288.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$54,779.84` (`398.0 MWh`) vs AEMO Baseline `A$44,692.51` (`513.0 MWh`) (**+10,087.33**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.98 | 8.20 | -8.7% |
| QLD1 | 7.34 | 6.46 | -12.0% |
| SA1 | 8.48 | 5.71 | -32.7% |
| TAS1 | 17.73 | 11.62 | -34.5% |
| VIC1 | 16.86 | 11.27 | -33.1% |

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
