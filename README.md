# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T03:25:00+11:00`
- **Published (Sydney):** `2026-12-12T03:17:10.021021+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `0e9499698031daded294790cfb8cee686c05b07cd6b123061601fb9f12f78eec`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0325.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.67 | **163.68** | 149.4 / 163.5 / 178.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 161.06 | **170.32** | 156.1 / 169.4 / 186.9 | +0.0 MW | +0.0 MW |
| **SA1** | 148.04 | **152.17** | 138.2 / 151.7 / 167.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 120.19 | **117.78** | 108.0 / 118.2 / 126.1 | +0.0 MW | +100.0 MW |
| **VIC1** | 130.50 | **125.82** | 113.0 / 126.3 / 136.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1041` (`v3`: 825 · `v4`: 216)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$418,448.20` vs AEMO Baseline `A$314,160.15` (**+104,288.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$409,938.81` vs AEMO Baseline `A$306,006.16` (**+103,932.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,322.90` vs AEMO Baseline `A$10,262.66` (**-939.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$361,986.81` (`118.9 MWh`) vs AEMO Baseline `A$289,040.67` (`311.1 MWh`) (**+72,946.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.56 | 11.91 | -12.1% |
| QLD1 | 14.31 | 11.25 | -21.4% |
| SA1 | 24.99 | 16.86 | -32.5% |
| TAS1 | 13.59 | 10.65 | -21.6% |
| VIC1 | 17.59 | 13.20 | -25.0% |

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
