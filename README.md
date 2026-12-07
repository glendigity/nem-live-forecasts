# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T22:05:00+11:00`
- **Published (Sydney):** `2026-12-07T21:57:07.577969+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `bc9ff0320eda4bd9484682020b903360cb22e3c29fa7099c12cf096312acf6f0`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-2205.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 102.20 | **111.37** | 98.2 / 111.4 / 124.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 106.68 | **128.40** | 111.6 / 127.8 / 147.2 | +0.0 MW | -100.0 MW |
| **SA1** | 151.98 | **115.19** | 79.5 / 111.5 / 160.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 81.82 | **87.49** | 81.1 / 86.5 / 97.3 | +0.0 MW | -100.0 MW |
| **VIC1** | 85.21 | **93.86** | 82.4 / 94.0 / 105.3 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-07 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `8`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$16,960.10` vs AEMO Baseline `A$8,722.92` (**+8,237.18**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$16,726.77` vs AEMO Baseline `A$8,472.92` (**+8,253.85**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$212.66` (`415.2 MWh`) vs AEMO Baseline `A$-2,445.70` (`473.7 MWh`) (**+2,658.36**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.66 | 7.18 | -59.3% |
| QLD1 | 7.34 | 6.41 | -12.7% |
| SA1 | 103.19 | 54.98 | -46.7% |
| TAS1 | 16.99 | 18.20 | +7.1% |
| VIC1 | 11.67 | 16.58 | +42.1% |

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
