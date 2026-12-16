# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T05:35:00+11:00`
- **Published (Sydney):** `2026-12-17T05:27:14.086218+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `cd4b2f7494ff617dcf8130db71bd86f0ec86a80e937951e0f5443e8d06af8b89`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0535.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 130.32 | **119.99** | 107.1 / 120.8 / 130.5 | +100.0 MW | +100.0 MW |
| **QLD1** | 113.73 | **112.80** | 103.5 / 113.0 / 121.4 | +0.0 MW | +0.0 MW |
| **SA1** | 90.93 | **103.00** | 86.2 / 102.2 / 122.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 56.21 | **85.69** | 63.0 / 85.8 / 107.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 10.50 | **74.25** | 36.4 / 76.1 / 103.3 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2140` (`v3`: 825 · `v4`: 1315)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,113,999.22` vs AEMO Baseline `A$901,359.67` (**+212,639.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,098,003.69` vs AEMO Baseline `A$885,163.07` (**+212,840.62**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$26,254.85` vs AEMO Baseline `A$30,834.47` (**-4,579.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,117,159.27` (`430.9 MWh`) vs AEMO Baseline `A$928,684.82` (`644.0 MWh`) (**+188,474.45**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.18 | 11.20 | -30.7% |
| QLD1 | 13.69 | 10.08 | -26.4% |
| SA1 | 48.03 | 40.44 | -15.8% |
| TAS1 | 14.69 | 12.20 | -17.0% |
| VIC1 | 16.84 | 13.46 | -20.1% |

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
