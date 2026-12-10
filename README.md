# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T01:10:00+11:00`
- **Published (Sydney):** `2026-12-11T01:02:11.957709+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `bd4a7c8560a8e0644b922b11e33104280401044d878a02d840e18fc9b7dc4e8d`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.89 | **158.99** | 146.9 / 159.3 / 170.3 | +100.0 MW | +0.0 MW |
| **QLD1** | 145.84 | **150.87** | 141.7 / 150.5 / 160.9 | +100.0 MW | +100.0 MW |
| **SA1** | 118.56 | **118.95** | 110.5 / 118.8 / 127.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 93.31 | **91.19** | 82.0 / 91.8 / 98.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 104.70 | **102.20** | 91.5 / 102.4 / 112.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `732`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$233,953.40` vs AEMO Baseline `A$186,012.88` (**+47,940.52**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$228,256.11` vs AEMO Baseline `A$181,238.65` (**+47,017.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,166.96` vs AEMO Baseline `A$6,844.33` (**-677.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$234,316.78` (`516.6 MWh`) vs AEMO Baseline `A$205,120.61` (`657.9 MWh`) (**+29,196.17**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.92 | 11.47 | -3.8% |
| QLD1 | 12.28 | 10.32 | -16.0% |
| SA1 | 26.65 | 17.08 | -35.9% |
| TAS1 | 12.07 | 9.61 | -20.3% |
| VIC1 | 13.55 | 10.75 | -20.6% |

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
