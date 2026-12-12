# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T00:40:00+11:00`
- **Published (Sydney):** `2026-12-13T00:32:09.259058+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `0fd2f571aff6cdee9931d65ffafd05915427aebc08e3d1e0b3df4de32227dc10`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 299.99 | **293.68** | 263.4 / 293.3 / 325.6 | +100.0 MW | +100.0 MW |
| **QLD1** | 260.13 | **276.96** | 252.6 / 274.9 / 306.9 | +100.0 MW | +0.0 MW |
| **SA1** | 263.69 | **276.51** | 251.8 / 274.7 / 306.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 241.20 | **234.75** | 187.2 / 237.7 / 273.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 275.50 | **277.15** | 251.8 / 276.5 / 304.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1284` (`v3`: 825 · `v4`: 459)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$522,171.22` vs AEMO Baseline `A$432,647.74` (**+89,523.48**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$511,909.36` vs AEMO Baseline `A$422,899.25` (**+89,010.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$12,768.38` vs AEMO Baseline `A$14,240.35` (**-1,471.97**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$488,513.21` (`365.4 MWh`) vs AEMO Baseline `A$372,897.54` (`270.5 MWh`) (**+115,615.67**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.57 | 11.45 | -15.6% |
| QLD1 | 14.66 | 10.97 | -25.2% |
| SA1 | 28.78 | 20.62 | -28.4% |
| TAS1 | 14.34 | 12.35 | -13.9% |
| VIC1 | 18.38 | 14.52 | -21.0% |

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
