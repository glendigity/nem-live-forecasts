# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T01:40:00+11:00`
- **Published (Sydney):** `2026-12-10T01:32:11.252579+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `a2d90ea89b9889f1f7f0e7e9618e61532f636ad0c0a729f5f6f7fbc21aee43da`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 117.39 | **112.87** | 98.6 / 113.2 / 126.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.08 | **107.45** | 95.3 / 107.4 / 119.9 | +0.0 MW | +0.0 MW |
| **SA1** | 46.77 | **59.37** | 40.4 / 54.5 / 93.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.09 | **1.62** | -1.2 / 1.2 / 6.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.10 | **3.06** | -0.7 / 2.4 / 9.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `444`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$122,799.05` vs AEMO Baseline `A$102,168.40` (**+20,630.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$119,338.19` vs AEMO Baseline `A$99,172.08` (**+20,166.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,542.99` vs AEMO Baseline `A$4,092.79` (**-549.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$154,394.14` (`981.5 MWh`) vs AEMO Baseline `A$126,730.27` (`893.5 MWh`) (**+27,663.87**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.22 | 9.80 | -4.1% |
| QLD1 | 10.04 | 8.10 | -19.3% |
| SA1 | 18.62 | 12.92 | -30.6% |
| TAS1 | 13.32 | 10.59 | -20.5% |
| VIC1 | 13.95 | 11.21 | -19.7% |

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
