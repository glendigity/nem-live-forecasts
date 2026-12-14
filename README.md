# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T17:55:00+11:00`
- **Published (Sydney):** `2026-12-14T17:47:11.268524+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `77d19eb38b7dc96bdfdd6751f81377b3e2a6c6650e43d1dff9572d8135c0377a`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1755.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 124.87 | **147.67** | 127.3 / 146.4 / 172.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 114.66 | **142.20** | 122.3 / 140.6 / 167.0 | +0.0 MW | +0.0 MW |
| **SA1** | 111.11 | **115.36** | 96.5 / 115.4 / 134.2 | -100.0 MW | -100.0 MW |
| **TAS1** | 92.72 | **89.79** | 71.4 / 91.2 / 103.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 91.54 | **85.01** | 63.6 / 86.3 / 102.6 | +0.0 MW | -100.0 MW |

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
