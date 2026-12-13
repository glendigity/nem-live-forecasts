# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T18:15:00+11:00`
- **Published (Sydney):** `2026-12-13T18:07:42.684113+11:00` (**`+138s`** before interval start)
- **SHA-256 Digest:** `d2fec793d5b1000df804dbcc4d2ce2c4a2e1ee4e14ae00f3ffe57b79ae98f1a2`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1815.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 177.92 | **182.66** | 158.7 / 181.9 / 209.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 139.40 | **154.21** | 134.2 / 152.7 / 178.9 | -100.0 MW | +0.0 MW |
| **SA1** | 147.08 | **156.13** | 131.1 / 153.8 / 188.9 | +0.0 MW | -100.0 MW |
| **TAS1** | 129.44 | **120.41** | 99.3 / 121.7 / 137.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 137.54 | **132.29** | 108.8 / 133.6 / 151.6 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1493` (`v3`: 825 · `v4`: 668)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$535,962.30` vs AEMO Baseline `A$413,920.19` (**+122,042.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$524,158.45` vs AEMO Baseline `A$402,597.31` (**+121,561.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,019.63` vs AEMO Baseline `A$18,716.54` (**-1,696.92**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$586,118.46` (`792.5 MWh`) vs AEMO Baseline `A$457,243.02` (`736.7 MWh`) (**+128,875.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.67 | 11.29 | -17.4% |
| QLD1 | 14.59 | 10.96 | -24.9% |
| SA1 | 28.72 | 20.06 | -30.2% |
| TAS1 | 14.14 | 12.20 | -13.7% |
| VIC1 | 17.72 | 14.06 | -20.6% |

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
