# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T15:25:00+11:00`
- **Published (Sydney):** `2026-12-14T15:17:11.280986+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `c2e7c571b4dc7cdd31a93663977679817e29059a62e4d8dac096a6ea0991bb9e`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1525.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 124.69 | **153.77** | 106.3 / 147.8 / 218.4 | +0.0 MW | -100.0 MW |
| **QLD1** | 97.08 | **102.10** | 87.9 / 101.8 / 117.4 | +0.0 MW | +0.0 MW |
| **SA1** | 180.00 | **203.23** | 159.4 / 199.5 / 260.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 40.00 | **22.11** | -3.8 / 23.0 / 46.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 25.13 | **19.94** | 6.5 / 20.9 / 30.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1734` (`v3`: 825 · `v4`: 909)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$624,156.98` vs AEMO Baseline `A$486,145.19` (**+138,011.78**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$610,691.78` vs AEMO Baseline `A$472,930.90` (**+137,760.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,372.91` vs AEMO Baseline `A$22,235.75` (**-1,862.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$619,125.90` (`518.6 MWh`) vs AEMO Baseline `A$478,240.82` (`417.4 MWh`) (**+140,885.08**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.09 | 11.14 | -21.0% |
| QLD1 | 14.40 | 10.81 | -24.9% |
| SA1 | 27.11 | 19.10 | -29.5% |
| TAS1 | 14.59 | 12.02 | -17.6% |
| VIC1 | 17.04 | 13.35 | -21.7% |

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
