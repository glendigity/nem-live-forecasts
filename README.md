# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T00:05:00+11:00`
- **Published (Sydney):** `2026-12-12T23:57:12.425471+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `16bcc3329cab28e43a05ba5a53933a71f76a022ca7886be7644337769ba48574`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0005.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 299.99 | **294.28** | 268.0 / 293.6 / 323.0 | +100.0 MW | +0.0 MW |
| **QLD1** | 263.46 | **281.06** | 257.9 / 279.0 / 309.9 | +0.0 MW | +0.0 MW |
| **SA1** | 260.98 | **273.66** | 249.3 / 271.9 / 303.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 240.25 | **228.44** | 173.5 / 232.1 / 273.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 273.40 | **274.23** | 251.7 / 273.8 / 298.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1273` (`v3`: 825 · `v4`: 448)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$514,921.47` vs AEMO Baseline `A$427,814.57` (**+87,106.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$504,684.61` vs AEMO Baseline `A$418,082.75` (**+86,601.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$12,544.42` vs AEMO Baseline `A$14,046.67` (**-1,502.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$491,528.99` (`392.5 MWh`) vs AEMO Baseline `A$376,130.07` (`288.6 MWh`) (**+115,398.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.68 | 11.52 | -15.8% |
| QLD1 | 14.59 | 11.02 | -24.5% |
| SA1 | 28.77 | 20.65 | -28.2% |
| TAS1 | 14.40 | 12.28 | -14.7% |
| VIC1 | 18.44 | 14.57 | -21.0% |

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
