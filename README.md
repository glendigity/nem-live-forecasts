# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T14:30:00+11:00`
- **Published (Sydney):** `2026-12-10T14:22:55.030100+11:00` (**`+125s`** before interval start)
- **SHA-256 Digest:** `7fe50c4422318d065aa54708240641dcf15a37ea2ff8f16c2377c1f876e27341`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1430.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 38.78 | **51.83** | 35.1 / 50.2 / 73.4 | +0.0 MW | -100.0 MW |
| **QLD1** | 39.45 | **56.19** | 36.4 / 53.5 / 84.4 | +0.0 MW | -100.0 MW |
| **SA1** | -6.00 | **-9.30** | -25.3 / -7.4 / -0.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -47.36 | **-44.42** | -64.9 / -45.4 / -20.8 | +0.0 MW | -29.4 MW |
| **VIC1** | -45.00 | **-50.91** | -68.7 / -49.6 / -37.1 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `600`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$165,797.55` vs AEMO Baseline `A$159,699.23` (**+6,098.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$161,344.15` vs AEMO Baseline `A$155,985.29` (**+5,358.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$4,512.31` vs AEMO Baseline `A$5,073.83` (**-561.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$166,976.33` (`456.7 MWh`) vs AEMO Baseline `A$153,349.44` (`382.7 MWh`) (**+13,626.89**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.92 | 9.34 | -5.9% |
| QLD1 | 9.60 | 7.65 | -20.3% |
| SA1 | 28.75 | 17.97 | -37.5% |
| TAS1 | 11.52 | 9.01 | -21.8% |
| VIC1 | 11.13 | 9.47 | -14.9% |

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
