# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T07:10:00+11:00`
- **Published (Sydney):** `2026-12-11T07:02:13.037115+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `5340fa84c6ef39e8af8b36f26abc6e3f5102b0a15220e72864de6920faf42d14`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0710.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.10 | **83.48** | 66.9 / 84.3 / 97.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.83 | **87.15** | 69.6 / 87.5 / 103.2 | +0.0 MW | +100.0 MW |
| **SA1** | 83.71 | **64.23** | 39.0 / 64.6 / 87.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.20 | **62.76** | 42.3 / 64.2 / 78.4 | +0.0 MW | +100.0 MW |
| **VIC1** | 79.51 | **60.19** | 34.2 / 60.2 / 85.1 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `804`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$285,205.88` vs AEMO Baseline `A$228,450.61` (**+56,755.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$278,982.92` vs AEMO Baseline `A$223,134.71` (**+55,848.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,526.64` vs AEMO Baseline `A$7,232.32` (**-705.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$246,926.48` (`30.1 MWh`) vs AEMO Baseline `A$213,389.04` (`287.8 MWh`) (**+33,537.44**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.80 | 11.54 | -9.9% |
| QLD1 | 12.98 | 10.51 | -19.0% |
| SA1 | 25.49 | 16.41 | -35.6% |
| TAS1 | 11.91 | 9.54 | -19.9% |
| VIC1 | 13.38 | 10.57 | -21.0% |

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
