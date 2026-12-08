# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T10:00:00+11:00`
- **Published (Sydney):** `2026-12-09T09:53:26.043453+11:00` (**`+94s`** before interval start)
- **SHA-256 Digest:** `1e0e60345e293b649088b5311d69a5a259d1592e0b22bf8f3837c282a43cfc37`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 52.51 | **50.78** | 36.1 / 51.7 / 62.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 49.00 | **41.36** | 26.2 / 42.5 / 53.3 | +0.0 MW | +0.0 MW |
| **SA1** | -9.14 | **-9.41** | -18.2 / -9.1 / -1.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.09 | **1.71** | -1.1 / 1.4 / 5.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -50.11 | **-45.69** | -53.1 / -46.0 / -37.2 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `260`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$77,609.00` vs AEMO Baseline `A$54,089.28` (**+23,519.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$75,397.42` vs AEMO Baseline `A$52,226.49` (**+23,170.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,217.42` vs AEMO Baseline `A$2,561.67` (**-344.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$72,613.41` (`144.9 MWh`) vs AEMO Baseline `A$48,834.35` (`283.2 MWh`) (**+23,779.06**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.45 | 9.19 | -12.1% |
| QLD1 | 8.21 | 6.97 | -15.1% |
| SA1 | 8.54 | 6.38 | -25.3% |
| TAS1 | 16.21 | 11.44 | -29.5% |
| VIC1 | 15.70 | 10.68 | -32.0% |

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
