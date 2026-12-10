# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T15:55:00+11:00`
- **Published (Sydney):** `2026-12-10T15:47:47.238033+11:00` (**`+133s`** before interval start)
- **SHA-256 Digest:** `a34bb4f829d3685f6af8e080bbf3bc10f798de8ea99a321a62caf739554b6d82`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1555.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 64.02 | **70.21** | 56.1 / 69.8 / 86.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 60.69 | **70.61** | 50.6 / 68.5 / 98.8 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **-3.75** | -15.6 / -2.6 / 3.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -58.91 | **-46.63** | -81.9 / -45.8 / -11.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -260.60 | **-93.06** | -163.6 / -84.5 / -52.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `618`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$177,627.67` vs AEMO Baseline `A$165,412.48` (**+12,215.19**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$172,828.91` vs AEMO Baseline `A$161,323.05` (**+11,505.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$4,762.44` vs AEMO Baseline `A$5,315.09` (**-552.65**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$186,671.30` (`725.0 MWh`) vs AEMO Baseline `A$170,639.65` (`662.0 MWh`) (**+16,031.65**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.45 | 9.93 | -4.9% |
| QLD1 | 10.00 | 8.26 | -17.4% |
| SA1 | 27.93 | 17.52 | -37.3% |
| TAS1 | 11.91 | 9.22 | -22.6% |
| VIC1 | 11.80 | 9.91 | -16.1% |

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
