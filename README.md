# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T21:00:00+11:00`
- **Published (Sydney):** `2026-12-07T20:55:17.971364+11:00` (**`+-17s`** before interval start)
- **SHA-256 Digest:** `5db2742a94252702184da8d02373839452f27262f7a6d8c1873960440ba27a11`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-2100.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.65 | **137.13** | 119.2 / 136.7 / 157.1 | +100.0 MW | +0.0 MW |
| **QLD1** | 160.44 | **166.73** | 156.7 / 166.4 / 178.2 | +100.0 MW | +0.0 MW |
| **SA1** | 244.47 | **175.45** | 68.2 / 184.5 / 265.7 | +100.0 MW | +100.0 MW |
| **TAS1** | 20.24 | **21.85** | 17.3 / 20.7 / 30.7 | -100.0 MW | -100.0 MW |
| **VIC1** | 20.56 | **15.30** | 2.0 / 12.9 / 35.7 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-07 20:56 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `2`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$4,201.28` vs AEMO Baseline `A$-2,221.66` (**+6,422.94**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$4,117.95` vs AEMO Baseline `A$-2,279.99` (**+6,397.94**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$-3,418.36` (`498.2 MWh`) vs AEMO Baseline `A$144.24` (`560.1 MWh`) (**-3,562.61**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 2.89 | 4.19 | +44.8% |
| QLD1 | 14.17 | 2.73 | -80.8% |
| SA1 | 130.36 | 120.32 | -7.7% |
| TAS1 | 26.50 | 24.55 | -7.3% |
| VIC1 | 4.26 | 12.05 | +183.2% |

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
