# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T17:50:00+11:00`
- **Published (Sydney):** `2026-12-09T17:42:24.525990+11:00` (**`+156s`** before interval start)
- **SHA-256 Digest:** `5b9c1ceaeef0e0293f6dcbee25ca346637cb32cedf411cc0bf84000dfab157c2`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1750.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 99.35 | **106.19** | 91.3 / 105.5 / 123.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 103.04 | **109.73** | 99.8 / 108.6 / 123.7 | +0.0 MW | -100.0 MW |
| **SA1** | -70.26 | **-44.66** | -77.3 / -42.2 / -17.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -51.91 | **-17.29** | -46.4 / -25.2 / 33.4 | -100.0 MW | -100.0 MW |
| **VIC1** | -50.11 | **-45.13** | -55.6 / -45.2 / -34.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `354`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$124,472.06` vs AEMO Baseline `A$104,839.08` (**+19,632.98**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$121,364.89` vs AEMO Baseline `A$102,076.09` (**+19,288.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,118.43` vs AEMO Baseline `A$3,538.52` (**-420.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$132,819.12` (`755.7 MWh`) vs AEMO Baseline `A$114,957.29` (`795.5 MWh`) (**+17,861.83**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.73 | 10.12 | -5.7% |
| QLD1 | 10.87 | 8.46 | -22.2% |
| SA1 | 17.84 | 13.01 | -27.1% |
| TAS1 | 14.67 | 11.42 | -22.1% |
| VIC1 | 15.67 | 12.13 | -22.6% |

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
