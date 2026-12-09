# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T10:30:00+11:00`
- **Published (Sydney):** `2026-12-10T10:22:15.907481+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `d844221649f2a2d31a96f04f5f66a31ef460b87a6d092ba5797d59b3cbb827c4`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 57.52 | **61.19** | 52.5 / 61.0 / 70.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 55.58 | **56.53** | 49.3 / 56.1 / 65.3 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-6.40** | -16.4 / -5.7 / 0.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-8.34** | -16.4 / -7.6 / -2.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-13.86** | -20.8 / -14.3 / -5.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `552`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$177,322.29` vs AEMO Baseline `A$162,257.85` (**+15,064.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$173,152.23` vs AEMO Baseline `A$158,668.91` (**+14,483.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$4,008.92` vs AEMO Baseline `A$4,584.34` (**-575.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$168,919.14` (`379.5 MWh`) vs AEMO Baseline `A$155,194.46` (`384.5 MWh`) (**+13,724.68**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.30 | 9.53 | -7.5% |
| QLD1 | 9.89 | 7.89 | -20.2% |
| SA1 | 31.10 | 19.37 | -37.7% |
| TAS1 | 11.40 | 9.27 | -18.7% |
| VIC1 | 11.67 | 9.87 | -15.4% |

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
