# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T20:00:00+11:00`
- **Published (Sydney):** `2026-12-17T19:53:22.632785+11:00` (**`+98s`** before interval start)
- **SHA-256 Digest:** `47f93febf7f6092f5aeb210b0dee55924e30701626cd2f95f44152259fda4d23`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-2000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 168.18 | **160.27** | 146.0 / 160.4 / 174.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 160.45 | **165.06** | 151.6 / 164.3 / 180.8 | +0.0 MW | +0.0 MW |
| **SA1** | 106.93 | **108.98** | 95.1 / 109.2 / 122.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 76.93 | **84.92** | 74.4 / 83.6 / 99.6 | +100.0 MW | +0.0 MW |
| **VIC1** | 19.09 | **47.88** | 27.3 / 46.7 / 70.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2311` (`v3`: 825 · `v4`: 1486)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,136,947.66` vs AEMO Baseline `A$907,554.75` (**+229,392.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,119,777.62` vs AEMO Baseline `A$889,967.84` (**+229,809.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,876.76` vs AEMO Baseline `A$33,644.84` (**-4,768.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,142,357.36` (`593.6 MWh`) vs AEMO Baseline `A$944,860.12` (`720.2 MWh`) (**+197,497.23**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.75 | 11.49 | -31.4% |
| QLD1 | 14.79 | 10.77 | -27.2% |
| SA1 | 45.19 | 38.07 | -15.8% |
| TAS1 | 15.92 | 12.26 | -23.0% |
| VIC1 | 16.02 | 12.85 | -19.8% |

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
