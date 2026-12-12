# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T03:20:00+11:00`
- **Published (Sydney):** `2026-12-13T03:12:09.242069+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `e490ebdfb31fb53cbf1caf86e662464885b0ebd7f0201bf7b3a43b0f6346a9f3`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0320.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 192.63 | **178.55** | 154.8 / 178.3 / 203.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 161.82 | **164.41** | 144.7 / 163.6 / 186.5 | +0.0 MW | +100.0 MW |
| **SA1** | 170.44 | **170.18** | 148.3 / 169.4 / 194.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 157.22 | **150.91** | 123.8 / 151.8 / 175.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 179.21 | **172.91** | 152.2 / 172.6 / 194.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1314` (`v3`: 825 · `v4`: 489)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$560,045.31` vs AEMO Baseline `A$447,975.76` (**+112,069.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$549,560.94` vs AEMO Baseline `A$438,011.86` (**+111,549.08**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$13,138.60` vs AEMO Baseline `A$14,589.82` (**-1,451.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$520,924.54` (`207.7 MWh`) vs AEMO Baseline `A$412,632.62` (`220.8 MWh`) (**+108,291.93**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.18 | 11.69 | -17.6% |
| QLD1 | 14.98 | 11.19 | -25.3% |
| SA1 | 28.50 | 20.47 | -28.2% |
| TAS1 | 14.52 | 12.45 | -14.3% |
| VIC1 | 18.46 | 14.51 | -21.4% |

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
