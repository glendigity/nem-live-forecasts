# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T19:50:00+11:00`
- **Published (Sydney):** `2026-12-13T19:42:15.404876+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `b5bd20c00c94cdd42a2d2151345a59a17879f7f463c15124506fc9566a22ee7c`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1950.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 280.00 | **250.43** | 218.6 / 251.2 / 281.0 | +100.0 MW | +0.0 MW |
| **QLD1** | 226.44 | **221.37** | 197.1 / 221.4 / 245.2 | +0.0 MW | +100.0 MW |
| **SA1** | 190.00 | **191.81** | 165.5 / 191.6 / 218.6 | +100.0 MW | +100.0 MW |
| **TAS1** | 84.07 | **110.40** | 87.3 / 106.9 / 143.7 | +0.0 MW | -100.0 MW |
| **VIC1** | 94.33 | **128.70** | 98.2 / 126.1 / 165.2 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1510` (`v3`: 825 · `v4`: 685)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$549,756.78` vs AEMO Baseline `A$435,030.69` (**+114,726.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$537,858.96` vs AEMO Baseline `A$423,498.36` (**+114,360.60**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,071.91` vs AEMO Baseline `A$18,805.04` (**-1,733.13**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$600,311.12` (`710.2 MWh`) vs AEMO Baseline `A$465,116.25` (`566.1 MWh`) (**+135,194.88**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.83 | 11.34 | -18.0% |
| QLD1 | 14.67 | 11.01 | -25.0% |
| SA1 | 28.88 | 20.17 | -30.2% |
| TAS1 | 14.28 | 12.27 | -14.1% |
| VIC1 | 17.93 | 14.13 | -21.2% |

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
