# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T20:10:00+11:00`
- **Published (Sydney):** `2026-12-11T20:03:28.285190+11:00` (**`+92s`** before interval start)
- **SHA-256 Digest:** `6cbb6e6586394bc2ac9652d2e0851acf69ef1494b0efd94281e4b2f0bedf9e9b`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-2010.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 220.48 | **209.99** | 187.7 / 210.3 / 231.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 220.00 | **229.56** | 208.9 / 228.7 / 252.0 | +100.0 MW | +0.0 MW |
| **SA1** | 170.70 | **173.02** | 152.9 / 171.9 / 196.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 137.47 | **118.63** | 91.7 / 119.5 / 142.9 | +100.0 MW | +100.0 MW |
| **VIC1** | 149.26 | **133.94** | 107.5 / 133.9 / 159.5 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-11 19:38 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `954` (`v3`: 825 · `v4`: 129)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$319,715.20` vs AEMO Baseline `A$240,043.38` (**+79,671.82**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$311,906.56` vs AEMO Baseline `A$232,722.73` (**+79,183.83**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$8,790.44` vs AEMO Baseline `A$9,591.65` (**-801.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$351,632.32` (`745.2 MWh`) vs AEMO Baseline `A$282,385.58` (`796.9 MWh`) (**+69,246.75**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.66 | 11.38 | -10.1% |
| QLD1 | 13.40 | 10.68 | -20.3% |
| SA1 | 25.55 | 17.24 | -32.5% |
| TAS1 | 13.07 | 10.24 | -21.6% |
| VIC1 | 17.22 | 12.82 | -25.5% |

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
