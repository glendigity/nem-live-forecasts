# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T22:30:00+11:00`
- **Published (Sydney):** `2026-12-14T22:22:13.974628+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `4e270ed2b5e28b2c4449b4259568b0123aba5405033d9c4ad67479d6942396b6`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-2230.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 132.41 | **132.11** | 123.2 / 131.9 / 141.8 | +100.0 MW | +100.0 MW |
| **QLD1** | 111.01 | **117.74** | 110.3 / 117.3 / 126.6 | +0.0 MW | +0.0 MW |
| **SA1** | 120.44 | **122.31** | 111.6 / 122.0 / 133.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 97.84 | **97.73** | 90.6 / 97.6 / 105.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 110.19 | **108.80** | 99.7 / 108.8 / 117.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1817` (`v3`: 825 · `v4`: 992)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$618,124.58` vs AEMO Baseline `A$436,731.55` (**+181,393.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$604,160.10` vs AEMO Baseline `A$422,733.93` (**+181,426.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,379.78` vs AEMO Baseline `A$23,217.11` (**-1,837.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$645,977.11` (`677.9 MWh`) vs AEMO Baseline `A$484,140.57` (`838.6 MWh`) (**+161,836.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.61 | 12.00 | -31.9% |
| QLD1 | 14.76 | 10.82 | -26.7% |
| SA1 | 26.94 | 19.00 | -29.5% |
| TAS1 | 14.71 | 11.92 | -18.9% |
| VIC1 | 16.87 | 13.23 | -21.5% |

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
