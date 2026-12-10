# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T08:25:00+11:00`
- **Published (Sydney):** `2026-12-11T08:17:07.089821+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `d608adda9f50d7592d69d7426aa3308e532e7e921e63f515c9b7ef657063422c`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0825.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 52.51 | **64.06** | 48.3 / 63.2 / 82.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 51.60 | **65.43** | 48.2 / 63.7 / 87.7 | +0.0 MW | +0.0 MW |
| **SA1** | 75.54 | **16.95** | -14.5 / 14.2 / 59.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 26.93 | **25.08** | 13.8 / 25.0 / 36.7 | +0.0 MW | -100.0 MW |
| **VIC1** | -7.48 | **-3.13** | -14.1 / -4.0 / 10.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `816`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$285,316.95` vs AEMO Baseline `A$236,830.79` (**+48,486.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$279,041.07` vs AEMO Baseline `A$231,331.56` (**+47,709.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,542.44` vs AEMO Baseline `A$7,257.50` (**-715.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$272,446.65` (`39.6 MWh`) vs AEMO Baseline `A$228,733.87` (`139.1 MWh`) (**+43,712.78**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.81 | 11.50 | -10.2% |
| QLD1 | 12.94 | 10.49 | -19.0% |
| SA1 | 25.34 | 16.47 | -35.0% |
| TAS1 | 11.84 | 9.53 | -19.5% |
| VIC1 | 13.34 | 10.56 | -20.9% |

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
