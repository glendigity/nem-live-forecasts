# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T20:30:00+11:00`
- **Published (Sydney):** `2026-12-13T20:22:11.574148+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `9e3bf5bb98f92c4490c2e2cec460ede807002b61434b73230756ae09b83729a8`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-2030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 279.01 | **213.31** | 178.7 / 215.4 / 243.7 | +100.0 MW | +100.0 MW |
| **QLD1** | 220.00 | **187.94** | 160.9 / 189.2 / 211.9 | +0.0 MW | +0.0 MW |
| **SA1** | 140.01 | **146.03** | 129.9 / 145.3 / 164.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.12 | **74.68** | 70.5 / 74.3 / 80.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 56.88 | **73.75** | 58.3 / 71.6 / 95.1 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1516` (`v3`: 825 · `v4`: 691)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$559,103.16` vs AEMO Baseline `A$440,590.98` (**+118,512.17**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$547,124.51` vs AEMO Baseline `A$428,986.15` (**+118,138.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,079.69` vs AEMO Baseline `A$18,813.17` (**-1,733.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$602,711.82` (`656.0 MWh`) vs AEMO Baseline `A$471,098.85` (`537.6 MWh`) (**+131,612.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.03 | 11.39 | -18.8% |
| QLD1 | 14.74 | 11.03 | -25.2% |
| SA1 | 28.80 | 20.13 | -30.1% |
| TAS1 | 14.33 | 12.30 | -14.2% |
| VIC1 | 17.99 | 14.15 | -21.3% |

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
