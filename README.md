# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T18:40:00+11:00`
- **Published (Sydney):** `2026-12-14T18:32:11.209213+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `a7c92686c35afb5713d69110b36f5754f2286b1d185299cad51914b593aa7a4e`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1840.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 135.85 | **139.02** | 126.8 / 138.7 / 152.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 125.81 | **140.27** | 127.8 / 138.8 / 157.4 | +0.0 MW | +0.0 MW |
| **SA1** | 124.76 | **135.10** | 112.0 / 134.0 / 161.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 89.44 | **101.22** | 85.4 / 99.8 / 121.4 | +0.0 MW | -100.0 MW |
| **VIC1** | 90.07 | **133.13** | 99.4 / 132.4 / 167.3 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1775` (`v3`: 825 · `v4`: 950)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$618,707.13` vs AEMO Baseline `A$442,155.48` (**+176,551.64**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$604,850.98` vs AEMO Baseline `A$428,341.19` (**+176,509.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,879.50` vs AEMO Baseline `A$22,724.80` (**-1,845.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$653,720.58` (`678.4 MWh`) vs AEMO Baseline `A$492,062.11` (`786.6 MWh`) (**+161,658.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.75 | 12.07 | -32.0% |
| QLD1 | 14.96 | 10.92 | -27.0% |
| SA1 | 26.89 | 19.08 | -29.1% |
| TAS1 | 14.89 | 12.02 | -19.3% |
| VIC1 | 17.01 | 13.30 | -21.8% |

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
