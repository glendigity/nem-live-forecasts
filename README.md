# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T22:40:00+11:00`
- **Published (Sydney):** `2026-12-12T22:32:39.819683+11:00` (**`+141s`** before interval start)
- **SHA-256 Digest:** `393369d0d5d2c296d4be904ef80fedab58234c030bee9391ac879a6ccf1b640a`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-2240.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 317.20 | **303.67** | 272.3 / 304.0 / 334.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 295.00 | **307.02** | 279.7 / 305.7 / 337.4 | +100.0 MW | +100.0 MW |
| **SA1** | 257.31 | **270.64** | 248.7 / 269.0 / 297.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 232.96 | **221.76** | 158.1 / 226.2 / 272.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 267.68 | **271.96** | 249.9 / 271.4 / 295.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1262` (`v3`: 825 · `v4`: 437)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$492,216.69` vs AEMO Baseline `A$407,246.99` (**+84,969.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$482,071.49` vs AEMO Baseline `A$397,613.92` (**+84,457.57**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$12,480.86` vs AEMO Baseline `A$13,984.21` (**-1,503.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$494,398.07` (`475.2 MWh`) vs AEMO Baseline `A$379,387.92` (`362.2 MWh`) (**+115,010.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.71 | 11.58 | -15.5% |
| QLD1 | 14.61 | 11.06 | -24.3% |
| SA1 | 28.80 | 20.69 | -28.2% |
| TAS1 | 14.34 | 12.11 | -15.6% |
| VIC1 | 18.39 | 14.51 | -21.1% |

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
