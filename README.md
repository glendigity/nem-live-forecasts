# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T10:15:00+11:00`
- **Published (Sydney):** `2026-12-11T10:07:11.653402+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `e61f2d93a69e61cf563c7803740fb7192429fadc82b686affd04cdaf4d323dcd`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.02 | **82.21** | 71.4 / 82.4 / 92.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 77.82 | **79.13** | 69.8 / 78.9 / 89.4 | +0.0 MW | +0.0 MW |
| **SA1** | -5.22 | **-4.29** | -9.2 / -4.2 / 0.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-7.38** | -10.9 / -7.4 / -3.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -7.01 | **-6.96** | -12.4 / -6.6 / -2.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `15`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$-1,730.22` vs AEMO Baseline `A$5,920.09` (**-7,650.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$-1,938.56` vs AEMO Baseline `A$5,620.09` (**-7,558.65**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$174.64` vs AEMO Baseline `A$149.80` (**+24.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,283.14` (`391.1 MWh`) vs AEMO Baseline `A$-2,061.89` (`358.5 MWh`) (**+3,345.03**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 5.50 | 5.61 | +2.0% |
| QLD1 | 9.80 | 8.31 | -15.2% |
| SA1 | 9.12 | 6.25 | -31.4% |
| TAS1 | 8.34 | 5.44 | -34.8% |
| VIC1 | 9.36 | 7.70 | -17.7% |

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
