# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T10:25:00+11:00`
- **Published (Sydney):** `2026-12-15T10:17:10.491287+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `80885e9f738cc3b616e7699249bfd32b9be2e033f8180d59359a97e9c9574e72`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-1025.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.24 | **111.08** | 98.5 / 111.1 / 124.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 88.34 | **87.66** | 78.0 / 87.8 / 97.3 | +0.0 MW | +0.0 MW |
| **SA1** | 140.00 | **128.28** | 82.3 / 132.1 / 163.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -14.20 | **4.26** | -12.7 / 1.3 / 30.8 | +0.0 MW | -100.0 MW |
| **VIC1** | -13.45 | **-4.18** | -11.8 / -5.4 / 7.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1954` (`v3`: 825 · `v4`: 1129)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,050,213.42` vs AEMO Baseline `A$913,282.68` (**+136,930.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,035,550.38` vs AEMO Baseline `A$898,314.64` (**+137,235.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$23,656.49` vs AEMO Baseline `A$27,715.92` (**-4,059.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,041,108.46` (`388.5 MWh`) vs AEMO Baseline `A$891,952.44` (`204.1 MWh`) (**+149,156.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.92 | 11.59 | -31.5% |
| QLD1 | 14.00 | 10.39 | -25.8% |
| SA1 | 50.66 | 42.68 | -15.8% |
| TAS1 | 14.44 | 11.83 | -18.1% |
| VIC1 | 16.52 | 13.04 | -21.1% |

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
