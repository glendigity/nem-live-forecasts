# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T00:15:00+11:00`
- **Published (Sydney):** `2026-12-08T00:07:11.173784+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `ba320f80b821ec25739cbddcf473907d22b8784b0bce44d00b03ef292dda0296`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 104.94 | **102.04** | 95.2 / 102.2 / 108.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 98.84 | **102.61** | 96.1 / 102.6 / 109.5 | +0.0 MW | +0.0 MW |
| **SA1** | 101.02 | **98.21** | 89.0 / 98.7 / 106.1 | +0.0 MW | -100.0 MW |
| **TAS1** | 92.12 | **92.48** | 88.4 / 92.2 / 97.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 100.02 | **100.20** | 93.3 / 100.1 / 107.7 | -0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `38`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$11,494.11` vs AEMO Baseline `A$3,290.73` (**+8,203.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$11,036.56` vs AEMO Baseline `A$2,706.79` (**+8,329.77**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$11,367.41` (`516.9 MWh`) vs AEMO Baseline `A$9,844.92` (`595.8 MWh`) (**+1,522.49**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.43 | 6.38 | -32.4% |
| QLD1 | 8.22 | 6.26 | -23.8% |
| SA1 | 64.15 | 27.93 | -56.5% |
| TAS1 | 12.21 | 12.30 | +0.7% |
| VIC1 | 11.57 | 10.10 | -12.7% |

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
