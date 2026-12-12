# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T07:55:00+11:00`
- **Published (Sydney):** `2026-12-13T07:47:15.066033+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `4c7945d0e5a9e44e521c50838f7fc903565a05b12c4227aa781458022790826d`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0755.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 43.69 | **52.09** | 41.1 / 51.5 / 65.3 | -100.0 MW | +0.0 MW |
| **QLD1** | 42.22 | **51.28** | 40.6 / 50.5 / 64.7 | +0.0 MW | +0.0 MW |
| **SA1** | 43.50 | **48.73** | 31.8 / 47.7 / 69.1 | +0.0 MW | -100.0 MW |
| **TAS1** | 47.94 | **52.02** | 40.2 / 50.7 / 68.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 44.48 | **47.20** | 34.7 / 46.8 / 61.1 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1367` (`v3`: 825 · `v4`: 542)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$582,132.35` vs AEMO Baseline `A$464,900.98` (**+117,231.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$571,399.43` vs AEMO Baseline `A$454,676.97` (**+116,722.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$14,928.08` vs AEMO Baseline `A$16,400.45` (**-1,472.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$553,747.99` (`38.4 MWh`) vs AEMO Baseline `A$443,285.56` (`105.9 MWh`) (**+110,462.43**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.12 | 11.60 | -17.9% |
| QLD1 | 14.84 | 11.13 | -25.0% |
| SA1 | 27.82 | 20.05 | -27.9% |
| TAS1 | 14.27 | 12.24 | -14.3% |
| VIC1 | 18.12 | 14.28 | -21.2% |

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
