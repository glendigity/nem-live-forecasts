# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T22:05:00+11:00`
- **Published (Sydney):** `2026-12-12T21:57:10.285709+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `925b83ced2cee5f01821f254bc96628e014a7bb04a8498a7a93168c22167ad31`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-2205.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 299.98 | **271.07** | 231.0 / 271.6 / 309.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 263.45 | **258.69** | 224.6 / 258.6 / 292.4 | +0.0 MW | +0.0 MW |
| **SA1** | 270.01 | **267.06** | 235.4 / 266.4 / 300.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 238.34 | **207.31** | 125.1 / 208.0 / 288.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 277.83 | **261.01** | 224.2 / 261.3 / 296.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1250` (`v3`: 825 · `v4`: 425)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$486,058.12` vs AEMO Baseline `A$405,831.41` (**+80,226.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$475,937.92` vs AEMO Baseline `A$396,205.01` (**+79,732.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$12,407.75` vs AEMO Baseline `A$13,889.58` (**-1,481.83**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$488,861.55` (`502.3 MWh`) vs AEMO Baseline `A$378,545.89` (`369.5 MWh`) (**+110,315.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.56 | 11.50 | -15.1% |
| QLD1 | 14.59 | 11.03 | -24.4% |
| SA1 | 28.93 | 20.77 | -28.2% |
| TAS1 | 14.34 | 12.05 | -15.9% |
| VIC1 | 18.41 | 14.50 | -21.2% |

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
