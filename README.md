# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T12:35:00+11:00`
- **Published (Sydney):** `2026-12-11T12:27:12.747222+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `8a91c5223a672b7e7dddbf78f48d084517d99572b92e10f8026f1e36038fd7f2`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1235.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.15 | **80.54** | 67.9 / 81.2 / 91.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 79.88 | **81.86** | 71.9 / 81.4 / 93.5 | +0.0 MW | +0.0 MW |
| **SA1** | 3.00 | **0.29** | -10.3 / 1.5 / 6.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -47.10 | **-18.63** | -45.1 / -17.8 / 5.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.35 | **-21.82** | -45.4 / -20.4 / -2.4 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `39`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$-4,015.64` vs AEMO Baseline `A$8,472.16` (**-12,487.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$-4,365.45` vs AEMO Baseline `A$8,063.30` (**-12,428.75**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$371.04` vs AEMO Baseline `A$382.95` (**-11.90**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$726.41` (`354.7 MWh`) vs AEMO Baseline `A$-2,985.68` (`273.9 MWh`) (**+3,712.09**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 3.92 | 4.09 | +4.5% |
| QLD1 | 7.52 | 5.87 | -22.0% |
| SA1 | 5.94 | 5.04 | -15.1% |
| TAS1 | 6.19 | 4.70 | -24.1% |
| VIC1 | 6.37 | 5.45 | -14.4% |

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
