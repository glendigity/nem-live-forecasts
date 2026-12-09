# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T23:50:00+11:00`
- **Published (Sydney):** `2026-12-09T23:42:09.210908+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `2f45a66e7205805522c0595d59b73b6ba5c87d313e847cf8b2fadb61a30f4e1e`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-2350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 116.65 | **116.46** | 106.6 / 116.5 / 126.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.08 | **110.00** | 101.9 / 109.7 / 119.0 | +0.0 MW | +0.0 MW |
| **SA1** | 87.03 | **85.52** | 57.8 / 86.0 / 111.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 6.51 | **17.73** | 7.2 / 14.5 / 38.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 7.02 | **25.80** | 13.0 / 22.9 / 46.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `426`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$122,700.52` vs AEMO Baseline `A$102,963.10` (**+19,737.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$119,259.26` vs AEMO Baseline `A$99,991.78` (**+19,267.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,486.51` vs AEMO Baseline `A$4,033.79` (**-547.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$148,585.37` (`980.1 MWh`) vs AEMO Baseline `A$122,756.61` (`887.2 MWh`) (**+25,828.76**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.27 | 9.86 | -3.9% |
| QLD1 | 10.21 | 8.20 | -19.7% |
| SA1 | 18.50 | 12.84 | -30.6% |
| TAS1 | 13.55 | 10.78 | -20.5% |
| VIC1 | 14.11 | 11.30 | -19.9% |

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
