# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T17:55:00+11:00`
- **Published (Sydney):** `2026-12-10T17:47:15.670771+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `5870a534e82537e057de3fa2abe3260f76e118c668df7a33a7037fc3ef6bdcc6`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1755.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 100.02 | **105.10** | 93.0 / 104.8 / 118.4 | +0.0 MW | -100.0 MW |
| **QLD1** | 105.08 | **128.43** | 107.3 / 124.1 / 164.9 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **13.20** | -3.5 / 8.2 / 46.6 | -100.0 MW | -100.0 MW |
| **TAS1** | -7.82 | **-6.83** | -11.4 / -7.2 / -1.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.01 | **-7.68** | -12.3 / -7.5 / -3.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `642`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$177,027.13` vs AEMO Baseline `A$165,369.54` (**+11,657.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$171,979.84` vs AEMO Baseline `A$161,088.45` (**+10,891.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$5,322.19` vs AEMO Baseline `A$5,911.92` (**-589.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$190,608.63` (`887.2 MWh`) vs AEMO Baseline `A$174,090.64` (`755.1 MWh`) (**+16,518.00**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.42 | 10.75 | -5.9% |
| QLD1 | 10.98 | 9.05 | -17.5% |
| SA1 | 27.12 | 17.04 | -37.2% |
| TAS1 | 12.13 | 9.54 | -21.4% |
| VIC1 | 13.23 | 10.59 | -20.0% |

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
