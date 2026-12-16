# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-16T23:05:00+11:00`
- **Published (Sydney):** `2026-12-16T22:57:17.013214+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `7b8950bea0a66031811652ede833e6153d9a6d56a3f7411c5fff8a1920a692c4`
- **DigiCert Timestamp Proof:** `receipts/20261216/seal-20261216-2305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.02 | **114.78** | 104.1 / 114.8 / 125.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 109.06 | **112.95** | 104.6 / 112.7 / 122.1 | +0.0 MW | +0.0 MW |
| **SA1** | 323.00 | **289.02** | 188.6 / 285.1 / 403.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 182.74 | **197.43** | 159.1 / 198.5 / 233.3 | +100.0 MW | +100.0 MW |
| **VIC1** | 207.33 | **230.65** | 183.6 / 227.9 / 285.2 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-16 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2064` (`v3`: 825 · `v4`: 1239)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,081,692.10` vs AEMO Baseline `A$906,758.71` (**+174,933.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,066,104.70` vs AEMO Baseline `A$891,019.00` (**+175,085.70**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$25,763.94` vs AEMO Baseline `A$30,313.03` (**-4,549.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,077,863.05` (`489.0 MWh`) vs AEMO Baseline `A$890,908.76` (`403.8 MWh`) (**+186,954.30**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.44 | 11.39 | -30.7% |
| QLD1 | 14.00 | 10.26 | -26.7% |
| SA1 | 49.27 | 41.55 | -15.7% |
| TAS1 | 14.76 | 12.12 | -17.9% |
| VIC1 | 16.73 | 13.18 | -21.2% |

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
