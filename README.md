# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-16T20:30:00+11:00`
- **Published (Sydney):** `2026-12-16T20:22:15.001646+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `c8fb612b0bb0170beaa545a0e8ca48970fa2b108d5a0cd59875310e16a72f4a6`
- **DigiCert Timestamp Proof:** `receipts/20261216/seal-20261216-2030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 143.00 | **141.49** | 131.9 / 141.3 / 151.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 139.08 | **149.73** | 140.0 / 148.8 / 162.2 | +0.0 MW | +0.0 MW |
| **SA1** | 214.94 | **215.55** | 195.5 / 214.3 / 239.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 160.13 | **155.90** | 140.6 / 156.4 / 169.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 180.33 | **177.46** | 163.4 / 176.9 / 193.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-16 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2035` (`v3`: 825 · `v4`: 1210)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,075,065.58` vs AEMO Baseline `A$903,759.79` (**+171,305.79**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,059,559.02` vs AEMO Baseline `A$888,098.42` (**+171,460.60**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$24,249.47` vs AEMO Baseline `A$28,474.17` (**-4,224.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,084,294.55` (`543.3 MWh`) vs AEMO Baseline `A$896,753.79` (`421.9 MWh`) (**+187,540.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.53 | 11.46 | -30.7% |
| QLD1 | 14.10 | 10.32 | -26.8% |
| SA1 | 49.67 | 41.90 | -15.6% |
| TAS1 | 14.78 | 12.10 | -18.2% |
| VIC1 | 16.74 | 13.17 | -21.4% |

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
