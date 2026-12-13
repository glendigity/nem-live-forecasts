# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T19:55:00+11:00`
- **Published (Sydney):** `2026-12-13T19:47:09.243281+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `cd61ee7ec55a2d3bfdb194529920b22263f42b713ce71e561a5718d5183ef02f`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1955.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 299.98 | **244.16** | 209.3 / 245.4 / 276.8 | +100.0 MW | +100.0 MW |
| **QLD1** | 241.07 | **215.61** | 186.5 / 216.0 / 243.7 | +0.0 MW | +100.0 MW |
| **SA1** | 190.00 | **188.16** | 166.0 / 188.0 / 210.7 | +100.0 MW | +100.0 MW |
| **TAS1** | 100.18 | **104.68** | 88.4 / 104.0 / 123.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 111.21 | **117.77** | 98.7 / 117.0 / 138.7 | +0.0 MW | +0.0 MW |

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
