# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T15:40:00+11:00`
- **Published (Sydney):** `2026-12-12T15:32:09.925049+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `298814ef7c66a1c83bf60b6ed46e9cd81383b6cc7c6f58269cef46b51cd1bbc4`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1540.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 96.20 | **99.54** | 87.5 / 99.8 / 111.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 88.90 | **93.13** | 83.6 / 92.4 / 105.4 | +0.0 MW | -100.0 MW |
| **SA1** | 180.00 | **185.86** | 129.0 / 188.0 / 236.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 11.22 | **29.46** | 4.4 / 26.8 / 63.6 | +0.0 MW | -100.0 MW |
| **VIC1** | 10.60 | **24.74** | 4.7 / 21.7 / 54.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1175` (`v3`: 825 · `v4`: 350)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$407,426.30` vs AEMO Baseline `A$341,462.52` (**+65,963.79**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$397,825.78` vs AEMO Baseline `A$332,425.28` (**+65,400.50**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,320.04` vs AEMO Baseline `A$11,403.58` (**-1,083.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$404,587.83` (`691.7 MWh`) vs AEMO Baseline `A$320,556.49` (`557.0 MWh`) (**+84,031.34**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.20 | 11.33 | -14.2% |
| QLD1 | 14.06 | 10.92 | -22.3% |
| SA1 | 24.67 | 17.06 | -30.9% |
| TAS1 | 12.99 | 10.21 | -21.4% |
| VIC1 | 16.64 | 12.46 | -25.1% |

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
