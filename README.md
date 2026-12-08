# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T08:40:00+11:00`
- **Published (Sydney):** `2026-12-09T08:32:35.360763+11:00` (**`+145s`** before interval start)
- **SHA-256 Digest:** `e3a2aebad3eb20b7561d48977dd2ac318112d2dae9e181ff8654426ed9d18b28`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0840.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 41.93 | **39.62** | 27.6 / 39.9 / 51.0 | +0.0 MW | +100.0 MW |
| **QLD1** | 40.00 | **34.55** | 20.0 / 34.9 / 48.4 | +0.0 MW | +100.0 MW |
| **SA1** | -6.00 | **-7.03** | -13.5 / -6.8 / -1.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.18 | **66.18** | 50.9 / 68.0 / 74.8 | +0.0 MW | +100.0 MW |
| **VIC1** | -44.35 | **-41.55** | -47.4 / -42.0 / -34.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `248`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$77,740.50` vs AEMO Baseline `A$49,522.73` (**+28,217.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$75,562.24` vs AEMO Baseline `A$47,768.27` (**+27,793.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,132.79` vs AEMO Baseline `A$2,474.43` (**-341.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$67,816.63` (`130.9 MWh`) vs AEMO Baseline `A$56,054.64` (`384.0 MWh`) (**+11,761.99**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.29 | 9.01 | -12.4% |
| QLD1 | 8.14 | 6.90 | -15.2% |
| SA1 | 8.88 | 6.57 | -26.1% |
| TAS1 | 16.70 | 11.57 | -30.7% |
| VIC1 | 16.20 | 10.78 | -33.4% |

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
