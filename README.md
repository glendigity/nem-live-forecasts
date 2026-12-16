# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-16T21:25:00+11:00`
- **Published (Sydney):** `2026-12-16T21:17:26.947968+11:00` (**`+154s`** before interval start)
- **SHA-256 Digest:** `b5be3196f13d9204053c680bd2b718d5e0138935e5834c99c5d648a571b10a73`
- **DigiCert Timestamp Proof:** `receipts/20261216/seal-20261216-2125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 130.06 | **128.31** | 119.6 / 128.3 / 137.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 128.12 | **136.93** | 128.2 / 136.3 / 147.6 | +0.0 MW | +0.0 MW |
| **SA1** | 205.01 | **225.45** | 203.7 / 222.4 / 256.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 143.78 | **147.69** | 135.0 / 147.3 / 161.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 161.33 | **170.93** | 157.2 / 169.4 / 189.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-16 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2047` (`v3`: 825 · `v4`: 1222)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,083,553.01` vs AEMO Baseline `A$902,576.30` (**+180,976.71**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,067,998.95` vs AEMO Baseline `A$886,906.59` (**+181,092.36**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$24,897.08` vs AEMO Baseline `A$29,444.49` (**-4,547.41**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,079,474.41` (`491.7 MWh`) vs AEMO Baseline `A$891,176.35` (`429.6 MWh`) (**+188,298.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.51 | 11.44 | -30.7% |
| QLD1 | 14.05 | 10.30 | -26.6% |
| SA1 | 49.48 | 41.74 | -15.6% |
| TAS1 | 14.76 | 12.09 | -18.0% |
| VIC1 | 16.71 | 13.15 | -21.3% |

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
