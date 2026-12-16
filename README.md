# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T10:40:00+11:00`
- **Published (Sydney):** `2026-12-17T10:32:15.471145+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `cb6868a8bd6147284f0a7960c210b0065440ce2800b4520324b0e72c3834ab0a`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.24 | **98.98** | 83.4 / 98.2 / 117.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 70.77 | **88.08** | 72.1 / 86.4 / 109.6 | +0.0 MW | +0.0 MW |
| **SA1** | 13.26 | **1.30** | -18.0 / 3.7 / 12.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -8.59 | **-9.06** | -12.4 / -9.1 / -5.3 | +0.0 MW | -100.0 MW |
| **VIC1** | -8.00 | **-7.69** | -13.9 / -7.3 / -2.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2199` (`v3`: 825 · `v4`: 1374)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,124,760.59` vs AEMO Baseline `A$933,171.03` (**+191,589.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,108,408.38` vs AEMO Baseline `A$916,293.60` (**+192,114.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$27,842.85` vs AEMO Baseline `A$32,636.53` (**-4,793.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,125,103.44` (`294.9 MWh`) vs AEMO Baseline `A$924,471.06` (`256.7 MWh`) (**+200,632.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.07 | 11.14 | -30.7% |
| QLD1 | 13.57 | 10.02 | -26.2% |
| SA1 | 47.20 | 39.82 | -15.6% |
| TAS1 | 14.65 | 12.27 | -16.3% |
| VIC1 | 16.51 | 13.26 | -19.7% |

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
