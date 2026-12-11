# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T12:55:00+11:00`
- **Published (Sydney):** `2026-12-11T12:47:21.799339+11:00` (**`+159s`** before interval start)
- **SHA-256 Digest:** `e05090cd5e237f54c3d0e37caae0c49e8e6476c69fe0b24f23cbb53acf684277`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1255.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.23 | **74.56** | 61.5 / 75.0 / 86.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 68.30 | **76.25** | 64.2 / 75.5 / 91.1 | +0.0 MW | +0.0 MW |
| **SA1** | 3.00 | **1.42** | -8.9 / 2.2 / 8.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -6.66 | **-10.09** | -17.9 / -9.4 / -4.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -13.45 | **-32.04** | -59.4 / -28.9 / -13.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `45`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$-4,015.64` vs AEMO Baseline `A$8,472.16` (**-12,487.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$-4,365.45` vs AEMO Baseline `A$8,063.30` (**-12,428.75**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$483.48` vs AEMO Baseline `A$506.56` (**-23.07**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,209.12` (`354.7 MWh`) vs AEMO Baseline `A$-2,793.39` (`273.9 MWh`) (**+4,002.51**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 3.39 | 3.65 | +7.5% |
| QLD1 | 7.40 | 5.63 | -24.0% |
| SA1 | 5.60 | 4.88 | -12.8% |
| TAS1 | 8.80 | 4.65 | -47.2% |
| VIC1 | 7.04 | 5.37 | -23.8% |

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
