# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T05:10:00+11:00`
- **Published (Sydney):** `2026-12-14T05:02:09.038944+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `c06679bb4f73bde8c9979124cfa5b821b0ff31ba5dd1bfa689211bed43b9472b`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0510.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 143.72 | **152.73** | 139.9 / 152.4 / 166.8 | -100.0 MW | +0.0 MW |
| **QLD1** | 116.97 | **131.82** | 121.3 / 131.3 / 143.8 | +0.0 MW | +0.0 MW |
| **SA1** | 112.44 | **124.91** | 111.6 / 123.9 / 141.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.18 | **92.71** | 85.8 / 92.3 / 101.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 101.93 | **107.94** | 97.4 / 107.9 / 118.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1616` (`v3`: 825 · `v4`: 791)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$633,270.14` vs AEMO Baseline `A$498,611.34` (**+134,658.79**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$620,624.40` vs AEMO Baseline `A$486,349.84` (**+134,274.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,733.73` vs AEMO Baseline `A$19,559.78` (**-1,826.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$593,860.14` (`82.9 MWh`) vs AEMO Baseline `A$465,210.33` (`109.6 MWh`) (**+128,649.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.03 | 11.20 | -20.2% |
| QLD1 | 14.41 | 10.76 | -25.3% |
| SA1 | 27.76 | 19.39 | -30.2% |
| TAS1 | 14.01 | 12.06 | -13.9% |
| VIC1 | 17.48 | 13.72 | -21.5% |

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
