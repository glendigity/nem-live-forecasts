# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T15:05:00+11:00`
- **Published (Sydney):** `2026-12-12T14:57:09.120014+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `de9423af87bc945a67ec09b715d22423476f352028e1dbfc0edcc780b61cb1e9`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1505.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 89.49 | **95.10** | 81.4 / 95.0 / 109.4 | +0.0 MW | -100.0 MW |
| **QLD1** | 83.42 | **89.52** | 77.9 / 88.4 / 105.2 | +0.0 MW | +0.0 MW |
| **SA1** | 175.99 | **180.35** | 116.6 / 181.2 / 243.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -8.44 | **-8.19** | -11.5 / -8.3 / -4.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.00 | **-7.48** | -13.0 / -7.4 / -2.2 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1169` (`v3`: 825 · `v4`: 344)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$408,489.59` vs AEMO Baseline `A$343,744.17` (**+64,745.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$398,939.33` vs AEMO Baseline `A$334,797.35` (**+64,141.98**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,272.29` vs AEMO Baseline `A$11,356.22` (**-1,083.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$396,228.87` (`645.4 MWh`) vs AEMO Baseline `A$317,212.48` (`487.9 MWh`) (**+79,016.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.24 | 11.36 | -14.2% |
| QLD1 | 14.07 | 10.94 | -22.3% |
| SA1 | 24.29 | 16.82 | -30.8% |
| TAS1 | 13.05 | 10.26 | -21.4% |
| VIC1 | 16.72 | 12.52 | -25.1% |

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
