# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T00:40:00+11:00`
- **Published (Sydney):** `2026-12-17T00:32:09.977532+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `e356ac261b5e162fce2583688bc318a059c661ea481081dc8164cd990675b798`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 125.90 | **121.16** | 112.9 / 121.3 / 129.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 112.70 | **116.70** | 109.0 / 116.5 / 125.2 | +0.0 MW | +0.0 MW |
| **SA1** | 130.44 | **135.33** | 122.3 / 134.1 / 152.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 86.09 | **86.09** | 81.6 / 85.9 / 91.1 | +0.0 MW | -100.0 MW |
| **VIC1** | 108.75 | **108.31** | 100.7 / 108.1 / 116.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2088` (`v3`: 825 · `v4`: 1263)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,117,634.19` vs AEMO Baseline `A$916,126.76` (**+201,507.43**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,101,713.66` vs AEMO Baseline `A$900,146.83` (**+201,566.83**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$25,849.41` vs AEMO Baseline `A$30,432.42` (**-4,583.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,114,824.71` (`361.8 MWh`) vs AEMO Baseline `A$928,847.18` (`444.3 MWh`) (**+185,977.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.40 | 11.38 | -30.6% |
| QLD1 | 13.95 | 10.25 | -26.5% |
| SA1 | 49.04 | 41.34 | -15.7% |
| TAS1 | 14.91 | 12.38 | -17.0% |
| VIC1 | 16.96 | 13.56 | -20.1% |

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
