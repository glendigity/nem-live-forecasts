# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T05:45:00+11:00`
- **Published (Sydney):** `2026-12-13T05:37:11.279492+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `ae193012ec89170f0e7aaa7a360c7d9de3a3cdde07b5bfcd682ed6e61f67a369`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0545.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.68 | **161.49** | 147.7 / 161.8 / 174.6 | +100.0 MW | +0.0 MW |
| **QLD1** | 151.11 | **157.21** | 145.8 / 156.7 / 170.2 | +67.7 MW | +0.0 MW |
| **SA1** | 146.56 | **149.29** | 137.6 / 149.0 / 162.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 138.07 | **135.75** | 125.4 / 136.1 / 145.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 151.81 | **149.91** | 138.1 / 150.2 / 160.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1344` (`v3`: 825 · `v4`: 519)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$578,142.30` vs AEMO Baseline `A$461,235.22` (**+116,907.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$567,507.93` vs AEMO Baseline `A$451,124.54` (**+116,383.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$14,388.44` vs AEMO Baseline `A$15,848.65` (**-1,460.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$515,294.59` (`78.4 MWh`) vs AEMO Baseline `A$408,499.78` (`128.5 MWh`) (**+106,794.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.14 | 11.64 | -17.7% |
| QLD1 | 14.93 | 11.17 | -25.2% |
| SA1 | 28.16 | 20.26 | -28.1% |
| TAS1 | 14.41 | 12.35 | -14.3% |
| VIC1 | 18.28 | 14.39 | -21.3% |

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
