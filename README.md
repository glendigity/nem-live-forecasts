# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T05:30:00+11:00`
- **Published (Sydney):** `2026-12-14T05:22:08.024017+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `37a89bc19b694e25758986a52d691ab4ce90dd9752a96fee406710c4eda8ce09`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0530.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.67 | **162.80** | 151.2 / 163.0 / 173.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 139.13 | **143.47** | 134.9 / 143.4 / 152.2 | +0.0 MW | +0.0 MW |
| **SA1** | 138.04 | **139.32** | 128.5 / 139.1 / 150.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 115.61 | **111.21** | 97.1 / 111.4 / 124.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 130.20 | **127.75** | 118.1 / 128.2 / 135.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1622` (`v3`: 825 · `v4`: 797)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$635,275.93` vs AEMO Baseline `A$498,611.34` (**+136,664.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$622,613.53` vs AEMO Baseline `A$486,349.84` (**+136,263.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,811.54` vs AEMO Baseline `A$19,657.41` (**-1,845.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$584,832.24` (`64.9 MWh`) vs AEMO Baseline `A$456,616.53` (`109.6 MWh`) (**+128,215.71**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.04 | 11.18 | -20.3% |
| QLD1 | 14.39 | 10.74 | -25.3% |
| SA1 | 27.71 | 19.35 | -30.2% |
| TAS1 | 13.98 | 12.05 | -13.8% |
| VIC1 | 17.46 | 13.71 | -21.5% |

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
