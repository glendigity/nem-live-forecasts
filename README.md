# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T07:45:00+11:00`
- **Published (Sydney):** `2026-12-09T07:37:21.530804+11:00` (**`+159s`** before interval start)
- **SHA-256 Digest:** `908bde7adc9395bac29119525bf16ae7cacc99036fe9867c54ff3b2af5215ef3`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0745.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 52.93 | **47.88** | 33.0 / 48.7 / 60.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 51.60 | **49.89** | 40.5 / 50.0 / 58.6 | +0.0 MW | +0.0 MW |
| **SA1** | -7.01 | **-6.80** | -11.9 / -6.9 / -1.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.18 | **68.31** | 52.6 / 69.7 / 78.9 | +100.0 MW | +0.0 MW |
| **VIC1** | -6.75 | **-6.62** | -11.9 / -6.7 / -1.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `236`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$73,636.28` vs AEMO Baseline `A$48,213.72` (**+25,422.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$71,582.64` vs AEMO Baseline `A$46,546.13` (**+25,036.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,077.35` vs AEMO Baseline `A$2,376.79` (**-299.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$64,073.27` (`199.2 MWh`) vs AEMO Baseline `A$52,416.69` (`428.1 MWh`) (**+11,656.58**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.74 | 8.50 | -12.7% |
| QLD1 | 7.91 | 6.72 | -15.1% |
| SA1 | 8.74 | 5.81 | -33.5% |
| TAS1 | 17.55 | 11.81 | -32.7% |
| VIC1 | 16.82 | 11.14 | -33.8% |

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
