# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T05:55:00+11:00`
- **Published (Sydney):** `2026-12-12T05:47:10.496254+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `42e8c581d562aec1edcc48c3a267989621d04cc16d13eb29a8d72d60c52d1dc0`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0555.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.89 | **160.58** | 140.2 / 159.5 / 184.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 160.51 | **170.82** | 150.8 / 169.0 / 195.8 | +0.0 MW | +0.0 MW |
| **SA1** | 146.21 | **152.57** | 129.1 / 151.5 / 178.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 121.55 | **115.61** | 99.9 / 116.2 / 129.2 | +0.0 MW | +100.0 MW |
| **VIC1** | 131.97 | **128.70** | 95.0 / 130.0 / 157.4 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1071` (`v3`: 825 · `v4`: 246)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$426,318.44` vs AEMO Baseline `A$322,963.68` (**+103,354.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$417,746.33` vs AEMO Baseline `A$314,743.03` (**+103,003.30**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,559.12` vs AEMO Baseline `A$10,585.05` (**-1,025.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$354,471.29` (`50.9 MWh`) vs AEMO Baseline `A$284,381.82` (`238.8 MWh`) (**+70,089.47**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.43 | 11.82 | -12.0% |
| QLD1 | 14.47 | 11.26 | -22.2% |
| SA1 | 24.88 | 16.71 | -32.8% |
| TAS1 | 13.52 | 10.59 | -21.7% |
| VIC1 | 17.45 | 13.10 | -24.9% |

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
