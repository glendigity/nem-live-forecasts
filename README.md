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

- **Last updated (Sydney):** `2026-12-11 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `959` (`v3`: 825 · `v4`: 134)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$328,662.61` vs AEMO Baseline `A$242,655.09` (**+86,007.52**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$320,787.30` vs AEMO Baseline `A$235,267.77` (**+85,519.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$8,803.23` vs AEMO Baseline `A$9,604.92` (**-801.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$355,390.99` (`689.6 MWh`) vs AEMO Baseline `A$288,494.50` (`774.8 MWh`) (**+66,896.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.65 | 11.37 | -10.1% |
| QLD1 | 13.46 | 10.71 | -20.4% |
| SA1 | 25.54 | 17.22 | -32.6% |
| TAS1 | 13.05 | 10.23 | -21.6% |
| VIC1 | 17.18 | 12.81 | -25.4% |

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
