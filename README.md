# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T09:45:00+11:00`
- **Published (Sydney):** `2026-12-14T09:37:10.069320+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `6f67438c6df7d9213ab0c96db42379fe492b8dd70c4f971673c47bf9688165c5`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0945.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.24 | **109.49** | 96.9 / 109.4 / 122.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 85.51 | **87.35** | 78.0 / 87.4 / 97.0 | +0.0 MW | +0.0 MW |
| **SA1** | 52.53 | **63.57** | 44.0 / 62.5 / 87.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.06 | **72.16** | 63.0 / 72.7 / 79.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 16.56 | **30.72** | 15.3 / 29.0 / 51.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1674` (`v3`: 825 · `v4`: 849)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$635,995.66` vs AEMO Baseline `A$499,965.91` (**+136,029.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$623,233.87` vs AEMO Baseline `A$487,433.16` (**+135,800.70**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$19,747.01` vs AEMO Baseline `A$21,555.64` (**-1,808.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$611,060.44` (`40.7 MWh`) vs AEMO Baseline `A$475,967.52` (`32.8 MWh`) (**+135,092.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.83 | 11.04 | -20.2% |
| QLD1 | 14.19 | 10.63 | -25.1% |
| SA1 | 27.21 | 18.97 | -30.3% |
| TAS1 | 13.80 | 11.89 | -13.8% |
| VIC1 | 17.35 | 13.57 | -21.8% |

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
