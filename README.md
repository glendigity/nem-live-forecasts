# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T14:40:00+11:00`
- **Published (Sydney):** `2026-12-17T14:32:52.244632+11:00` (**`+128s`** before interval start)
- **SHA-256 Digest:** `af55698e4592f83c5468db82349fde7cf56a45be11b46968eb5dba4beade0883`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1440.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 51.00 | **74.03** | 43.0 / 73.3 / 106.7 | -100.0 MW | -100.0 MW |
| **QLD1** | 42.84 | **65.07** | 34.1 / 62.9 / 102.5 | -100.0 MW | -100.0 MW |
| **SA1** | -8.00 | **-8.91** | -19.7 / -7.6 / -3.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 72.99 | **-3.82** | -25.5 / -7.3 / 32.1 | +0.0 MW | +100.0 MW |
| **VIC1** | -19.99 | **-17.67** | -26.5 / -17.2 / -10.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2252` (`v3`: 825 · `v4`: 1427)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,140,980.34` vs AEMO Baseline `A$936,242.71` (**+204,737.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,124,292.60` vs AEMO Baseline `A$919,248.94` (**+205,043.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,477.28` vs AEMO Baseline `A$33,238.89` (**-4,761.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,131,041.60` (`277.7 MWh`) vs AEMO Baseline `A$930,759.54` (`290.4 MWh`) (**+200,282.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.38 | 11.27 | -31.2% |
| QLD1 | 14.24 | 10.45 | -26.6% |
| SA1 | 46.18 | 38.94 | -15.7% |
| TAS1 | 15.15 | 12.34 | -18.6% |
| VIC1 | 16.24 | 13.05 | -19.6% |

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
