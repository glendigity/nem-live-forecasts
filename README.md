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

- **Last updated (Sydney):** `2026-12-17 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2082` (`v3`: 825 · `v4`: 1257)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,116,266.84` vs AEMO Baseline `A$919,161.18` (**+197,105.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,100,429.63` vs AEMO Baseline `A$903,214.58` (**+197,215.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$25,820.47` vs AEMO Baseline `A$30,373.43` (**-4,552.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,112,908.36` (`368.6 MWh`) vs AEMO Baseline `A$925,756.63` (`413.5 MWh`) (**+187,151.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.40 | 11.38 | -30.7% |
| QLD1 | 13.96 | 10.25 | -26.6% |
| SA1 | 49.15 | 41.41 | -15.8% |
| TAS1 | 14.95 | 12.41 | -17.0% |
| VIC1 | 16.97 | 13.55 | -20.1% |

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
