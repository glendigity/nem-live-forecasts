# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T07:30:00+11:00`
- **Published (Sydney):** `2026-12-15T07:22:13.690662+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `d03d4bca24029a5fe5733831b87db4e2f28a7e41a339f6082cbe4dd8b7eaa2a8`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0730.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.24 | **104.52** | 87.8 / 105.8 / 118.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 90.61 | **88.74** | 76.5 / 89.6 / 98.6 | +0.0 MW | +0.0 MW |
| **SA1** | 23.50 | **48.91** | 14.6 / 43.9 / 97.7 | +100.0 MW | +100.0 MW |
| **TAS1** | 125.10 | **103.36** | 55.5 / 105.3 / 146.3 | +100.0 MW | -100.0 MW |
| **VIC1** | 24.15 | **41.46** | 15.3 / 38.8 / 74.4 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1918` (`v3`: 825 · `v4`: 1093)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$640,567.74` vs AEMO Baseline `A$487,209.26` (**+153,358.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$626,403.27` vs AEMO Baseline `A$472,778.30` (**+153,624.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$23,223.89` vs AEMO Baseline `A$25,177.78` (**-1,953.89**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$646,176.17` (`461.0 MWh`) vs AEMO Baseline `A$484,978.53` (`368.6 MWh`) (**+161,197.64**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.14 | 11.70 | -31.7% |
| QLD1 | 14.19 | 10.51 | -25.9% |
| SA1 | 25.90 | 18.30 | -29.3% |
| TAS1 | 14.28 | 11.63 | -18.6% |
| VIC1 | 16.30 | 12.84 | -21.2% |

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
