# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T16:10:00+11:00`
- **Published (Sydney):** `2026-12-13T16:02:10.662275+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `55dcd8017cf39c08dd763d636770d56e4d6924ee59995e4a4e1d25ec73991b85`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1610.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.96 | **97.65** | 85.5 / 97.3 / 111.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 75.83 | **78.88** | 69.7 / 78.2 / 90.9 | +0.0 MW | -100.0 MW |
| **SA1** | 87.51 | **105.79** | 79.2 / 102.3 / 145.0 | +0.0 MW | -100.0 MW |
| **TAS1** | 33.38 | **61.80** | 36.4 / 60.7 / 91.3 | -100.0 MW | -100.0 MW |
| **VIC1** | 0.42 | **47.03** | 11.6 / 46.9 / 81.8 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1469` (`v3`: 825 · `v4`: 644)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$547,567.13` vs AEMO Baseline `A$444,613.63` (**+102,953.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$536,017.96` vs AEMO Baseline `A$433,715.75` (**+102,302.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$16,356.76` vs AEMO Baseline `A$18,053.00` (**-1,696.23**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$568,477.19` (`624.6 MWh`) vs AEMO Baseline `A$435,298.77` (`428.4 MWh`) (**+133,178.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.70 | 11.27 | -17.8% |
| QLD1 | 14.55 | 10.93 | -24.9% |
| SA1 | 28.82 | 20.09 | -30.3% |
| TAS1 | 14.08 | 12.19 | -13.4% |
| VIC1 | 17.53 | 13.92 | -20.6% |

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
