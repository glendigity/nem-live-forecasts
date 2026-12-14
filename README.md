# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T03:05:00+11:00`
- **Published (Sydney):** `2026-12-15T02:57:11.070358+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `7604c521ce2cec8023387ea3bf30e4dc6440c722b12596b93781326ec6d156ce`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 150.59 | **147.30** | 137.4 / 147.5 / 156.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 110.13 | **115.08** | 108.1 / 114.8 / 122.8 | +0.0 MW | +0.0 MW |
| **SA1** | 132.16 | **137.62** | 128.1 / 136.8 / 149.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 115.88 | **115.40** | 109.6 / 115.4 / 121.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 130.50 | **130.31** | 122.2 / 130.3 / 138.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1867` (`v3`: 825 · `v4`: 1042)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$629,345.18` vs AEMO Baseline `A$462,167.44` (**+167,177.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$615,280.70` vs AEMO Baseline `A$447,953.15` (**+167,327.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,837.66` vs AEMO Baseline `A$23,661.18` (**-1,823.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$646,023.72` (`569.5 MWh`) vs AEMO Baseline `A$484,096.82` (`603.6 MWh`) (**+161,926.91**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.35 | 11.84 | -31.7% |
| QLD1 | 14.46 | 10.65 | -26.3% |
| SA1 | 26.37 | 18.61 | -29.4% |
| TAS1 | 14.46 | 11.75 | -18.7% |
| VIC1 | 16.56 | 13.01 | -21.4% |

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
