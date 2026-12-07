# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T23:50:00+11:00`
- **Published (Sydney):** `2026-12-07T23:42:12.102051+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `7814e46409c12b55379e4b4934e5b93d6f348c835ee40600bd12bbd6d241db32`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-2350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 91.71 | **91.03** | 86.3 / 91.2 / 95.4 | -100.0 MW | -100.0 MW |
| **QLD1** | 90.92 | **94.84** | 90.1 / 94.7 / 100.2 | +0.0 MW | -100.0 MW |
| **SA1** | 101.02 | **90.67** | 75.8 / 91.3 / 104.1 | -100.0 MW | -100.0 MW |
| **TAS1** | 78.72 | **79.38** | 76.9 / 79.2 / 82.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 85.21 | **85.49** | 80.6 / 85.5 / 90.4 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-07 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `32`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$20,634.29` vs AEMO Baseline `A$10,549.26` (**+10,085.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$20,285.07` vs AEMO Baseline `A$10,048.64` (**+10,236.43**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$10,444.44` (`401.7 MWh`) vs AEMO Baseline `A$10,593.26` (`519.0 MWh`) (**-148.81**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.09 | 6.84 | -32.2% |
| QLD1 | 9.15 | 6.76 | -26.1% |
| SA1 | 73.27 | 31.52 | -57.0% |
| TAS1 | 13.63 | 13.78 | +1.1% |
| VIC1 | 12.88 | 11.36 | -11.8% |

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
