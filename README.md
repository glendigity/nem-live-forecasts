# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T17:10:00+11:00`
- **Published (Sydney):** `2026-12-12T17:02:08.665447+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `dfc1c9dde08df63129af22cbaf840857b4746790e45c766952ff9ba0b396c09b`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1710.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.67 | **150.96** | 130.8 / 150.1 / 174.4 | +0.0 MW | -100.0 MW |
| **QLD1** | 120.14 | **143.35** | 121.8 / 140.8 / 172.9 | +0.0 MW | +0.0 MW |
| **SA1** | 381.00 | **510.34** | 337.9 / 489.1 / 753.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 92.65 | **92.22** | 68.5 / 93.6 / 111.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 95.92 | **105.05** | 74.2 / 106.1 / 132.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1198` (`v3`: 825 · `v4`: 373)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$412,839.38` vs AEMO Baseline `A$336,215.68` (**+76,623.71**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$403,028.57` vs AEMO Baseline `A$326,886.77` (**+76,141.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,789.07` vs AEMO Baseline `A$11,842.14` (**-1,053.07**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$424,804.90` (`704.2 MWh`) vs AEMO Baseline `A$334,015.39` (`575.1 MWh`) (**+90,789.50**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.20 | 11.30 | -14.4% |
| QLD1 | 14.12 | 10.88 | -22.9% |
| SA1 | 26.63 | 19.07 | -28.4% |
| TAS1 | 13.21 | 10.43 | -21.0% |
| VIC1 | 16.87 | 12.70 | -24.7% |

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
