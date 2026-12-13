# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T05:20:00+11:00`
- **Published (Sydney):** `2026-12-14T05:12:08.860984+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `5c9c651cab46c0fd0c7b30c6e8a28a9662dde56c4bd46dbe3ef0b914f77e4e13`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0520.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.67 | **164.27** | 152.9 / 164.5 / 175.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 139.13 | **144.95** | 136.1 / 144.8 / 154.1 | +0.0 MW | +0.0 MW |
| **SA1** | 139.30 | **142.81** | 129.4 / 142.7 / 156.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 116.21 | **114.29** | 102.2 / 114.8 / 125.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 130.87 | **129.07** | 115.1 / 129.8 / 140.6 | +0.0 MW | +0.0 MW |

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
