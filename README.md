# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T11:40:00+11:00`
- **Published (Sydney):** `2026-12-12T11:32:33.602912+11:00` (**`+147s`** before interval start)
- **SHA-256 Digest:** `e20974b516826e93cbcc45fd6eb4e514f08ba26908f1df069a8f6b85588de0be`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.23 | **72.01** | 61.9 / 72.1 / 82.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 79.88 | **78.15** | 67.7 / 78.4 / 87.9 | +0.0 MW | +0.0 MW |
| **SA1** | -5.19 | **-3.88** | -9.0 / -3.8 / 1.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -16.84 | **-12.14** | -21.6 / -12.9 / 0.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-12.19** | -25.2 / -11.7 / -0.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1132` (`v3`: 825 · `v4`: 307)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$420,151.72` vs AEMO Baseline `A$346,878.28` (**+73,273.43**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$411,104.79` vs AEMO Baseline `A$338,368.13` (**+72,736.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,067.63` vs AEMO Baseline `A$11,145.28` (**-1,077.65**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$419,837.84` (`238.2 MWh`) vs AEMO Baseline `A$338,871.32` (`142.2 MWh`) (**+80,966.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.35 | 11.54 | -13.5% |
| QLD1 | 14.30 | 11.05 | -22.7% |
| SA1 | 24.54 | 16.88 | -31.2% |
| TAS1 | 13.25 | 10.47 | -21.0% |
| VIC1 | 17.05 | 12.82 | -24.8% |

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
