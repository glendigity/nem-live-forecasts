# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T10:55:00+11:00`
- **Published (Sydney):** `2026-12-11T10:47:07.710063+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `1121dab8fec6e2cea4b1ec8552ee4e1c11c1d62736e5bf04260b2060fe780537`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1055.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.02 | **80.24** | 68.5 / 80.8 / 90.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.34 | **76.92** | 68.1 / 76.7 / 86.6 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **-2.87** | -8.0 / -3.0 / 2.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-6.64** | -10.0 / -6.9 / -2.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -7.48 | **-5.93** | -11.8 / -5.8 / -0.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `21`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$-2,030.68` vs AEMO Baseline `A$7,446.68` (**-9,477.35**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$-2,289.01` vs AEMO Baseline `A$7,096.68` (**-9,385.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$224.23` vs AEMO Baseline `A$206.72` (**+17.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$850.44` (`353.6 MWh`) vs AEMO Baseline `A$-2,003.34` (`304.3 MWh`) (**+2,853.77**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 4.58 | 4.95 | +8.1% |
| QLD1 | 8.44 | 7.13 | -15.5% |
| SA1 | 7.90 | 5.61 | -29.0% |
| TAS1 | 7.44 | 5.37 | -27.9% |
| VIC1 | 8.14 | 6.96 | -14.5% |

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
