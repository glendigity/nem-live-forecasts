# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T00:50:00+11:00`
- **Published (Sydney):** `2026-12-13T00:42:15.365704+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `150c27617f384502dcce874de847779b21c355cdebda369b4f89736e8bb31195`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0050.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 299.99 | **294.45** | 262.8 / 294.0 / 327.7 | +100.0 MW | +0.0 MW |
| **QLD1** | 260.13 | **277.78** | 252.3 / 275.7 / 309.2 | +0.0 MW | +0.0 MW |
| **SA1** | 264.72 | **278.51** | 252.6 / 276.6 / 310.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 243.75 | **232.48** | 174.0 / 236.2 / 280.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 277.37 | **279.58** | 252.8 / 278.8 / 308.5 | +0.0 MW | +0.0 MW |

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
