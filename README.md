# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T12:10:00+11:00`
- **Published (Sydney):** `2026-12-09T12:02:09.110436+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `ae6b1cb64a9642f284dc1bf239edefee45636837eaf520ade655f80afee3ed5d`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1210.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 30.55 | **42.05** | 30.2 / 41.1 / 57.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 27.00 | **37.78** | 25.5 / 36.0 / 56.3 | +0.0 MW | +0.0 MW |
| **SA1** | -140.00 | **-99.00** | -150.0 / -95.8 / -56.5 | -100.0 MW | -100.0 MW |
| **TAS1** | 0.08 | **1.14** | -3.2 / 1.3 / 4.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -25.13 | **-38.71** | -59.8 / -36.6 / -23.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `289`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$88,283.11` vs AEMO Baseline `A$66,248.62` (**+22,034.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$85,922.78` vs AEMO Baseline `A$64,235.82` (**+21,686.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,329.95` vs AEMO Baseline `A$2,684.69` (**-354.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$86,216.64` (`267.8 MWh`) vs AEMO Baseline `A$64,298.59` (`371.4 MWh`) (**+21,918.05**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.37 | 9.20 | -11.2% |
| QLD1 | 8.34 | 6.98 | -16.3% |
| SA1 | 10.15 | 7.46 | -26.5% |
| TAS1 | 15.09 | 10.97 | -27.3% |
| VIC1 | 15.18 | 10.50 | -30.8% |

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
