# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T19:00:00+11:00`
- **Published (Sydney):** `2026-12-17T18:52:12.100775+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `5dcf6c9f31bec68293543927006ca3d3a72bec68d6671875af23a207f1e6cb7f`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1900.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 143.42 | **148.32** | 127.0 / 147.1 / 173.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 150.97 | **164.93** | 143.5 / 162.7 / 193.6 | +0.0 MW | +0.0 MW |
| **SA1** | 26.00 | **7.37** | -21.7 / 7.4 / 38.2 | -100.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-3.13** | -9.1 / -5.1 / 10.6 | -100.0 MW | +0.0 MW |
| **VIC1** | -8.01 | **-1.05** | -9.7 / -2.7 / 13.2 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2299` (`v3`: 825 · `v4`: 1474)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,132,464.99` vs AEMO Baseline `A$908,505.04` (**+223,959.94**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,115,419.95` vs AEMO Baseline `A$891,051.47` (**+224,368.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,814.66` vs AEMO Baseline `A$33,586.70` (**-4,772.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,130,223.28` (`562.0 MWh`) vs AEMO Baseline `A$931,452.30` (`697.6 MWh`) (**+198,770.98**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.79 | 11.51 | -31.5% |
| QLD1 | 14.83 | 10.78 | -27.3% |
| SA1 | 45.28 | 38.17 | -15.7% |
| TAS1 | 15.91 | 12.28 | -22.8% |
| VIC1 | 15.98 | 12.85 | -19.5% |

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
