# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T09:00:00+11:00`
- **Published (Sydney):** `2026-12-15T08:52:09.081002+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `6b5d544000c2f8031120ce5dd0c647cb9e485c4bd4de707bda326aaa3fb896ef`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0900.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.52 | **107.41** | 95.9 / 107.3 / 119.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 84.25 | **87.17** | 77.8 / 87.1 / 96.9 | -100.0 MW | +0.0 MW |
| **SA1** | 40.50 | **45.36** | 24.2 / 43.3 / 73.2 | -100.0 MW | -100.0 MW |
| **TAS1** | 81.66 | **71.32** | 48.1 / 73.9 / 86.1 | -100.0 MW | +0.0 MW |
| **VIC1** | 78.10 | **36.49** | 9.7 / 34.2 / 71.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1936` (`v3`: 825 · `v4`: 1111)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,049,106.97` vs AEMO Baseline `A$897,731.83` (**+151,375.14**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,034,674.15` vs AEMO Baseline `A$883,001.29` (**+151,672.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$23,502.82` vs AEMO Baseline `A$25,553.44` (**-2,050.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,057,963.14` (`287.0 MWh`) vs AEMO Baseline `A$896,833.90` (`210.8 MWh`) (**+161,129.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.03 | 11.65 | -31.6% |
| QLD1 | 14.10 | 10.45 | -25.9% |
| SA1 | 50.62 | 42.47 | -16.1% |
| TAS1 | 14.24 | 11.64 | -18.3% |
| VIC1 | 16.34 | 12.85 | -21.3% |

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
