# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T18:10:00+11:00`
- **Published (Sydney):** `2026-12-14T18:02:07.262197+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `8de1ed313dd5c0c2362aa17a8461c532ccd38a3d802d1166417640c47aba0250`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1810.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.00 | **143.11** | 130.1 / 142.5 / 158.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 125.80 | **140.31** | 126.7 / 138.9 / 158.8 | +0.0 MW | +0.0 MW |
| **SA1** | 112.44 | **112.61** | 94.8 / 113.0 / 129.1 | -100.0 MW | -100.0 MW |
| **TAS1** | 90.16 | **92.59** | 76.7 / 93.0 / 107.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 87.32 | **88.51** | 71.3 / 88.5 / 105.7 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1763` (`v3`: 825 · `v4`: 938)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$620,575.30` vs AEMO Baseline `A$458,403.71` (**+162,171.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$606,844.15` vs AEMO Baseline `A$444,789.41` (**+162,054.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,753.44` vs AEMO Baseline `A$22,586.33` (**-1,832.89**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$638,435.35` (`646.8 MWh`) vs AEMO Baseline `A$483,767.72` (`635.7 MWh`) (**+154,667.63**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.72 | 12.10 | -31.7% |
| QLD1 | 14.86 | 10.94 | -26.4% |
| SA1 | 27.02 | 19.15 | -29.1% |
| TAS1 | 14.93 | 12.01 | -19.6% |
| VIC1 | 17.05 | 13.28 | -22.1% |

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
