# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T12:10:00+11:00`
- **Published (Sydney):** `2026-12-10T12:02:15.701064+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `47b94b554dc5d1b288290d577f9d336afeb3cd741597e314a0fd021bfddd34ed`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1210.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 57.85 | **63.57** | 54.3 / 63.5 / 73.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 55.55 | **59.75** | 50.8 / 58.9 / 71.7 | -100.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-5.23** | -14.0 / -4.7 / 1.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 72.16 | **9.99** | -4.7 / 8.3 / 31.1 | +0.0 MW | +100.0 MW |
| **VIC1** | -8.01 | **-5.78** | -12.6 / -5.5 / 0.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `570`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$176,169.71` vs AEMO Baseline `A$161,890.69` (**+14,279.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$171,907.98` vs AEMO Baseline `A$158,251.75` (**+13,656.23**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$4,111.13` vs AEMO Baseline `A$4,675.64` (**-564.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$167,841.98` (`296.7 MWh`) vs AEMO Baseline `A$154,901.76` (`330.3 MWh`) (**+12,940.22**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.15 | 9.46 | -6.8% |
| QLD1 | 9.74 | 7.79 | -20.0% |
| SA1 | 30.15 | 18.79 | -37.7% |
| TAS1 | 11.31 | 9.16 | -19.1% |
| VIC1 | 11.50 | 9.75 | -15.2% |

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
