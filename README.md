# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T05:05:00+11:00`
- **Published (Sydney):** `2026-12-11T04:57:10.316058+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `abff1c25d1ada9e8d763373d29a632b3df42e85b21aa55faf59b44dec3b1a83f`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0505.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.89 | **165.24** | 143.8 / 165.0 / 187.8 | +0.0 MW | +100.0 MW |
| **QLD1** | 147.71 | **164.33** | 144.4 / 162.4 / 189.0 | +0.0 MW | +0.0 MW |
| **SA1** | 114.95 | **114.94** | 102.3 / 115.2 / 126.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 91.80 | **87.80** | 73.3 / 89.5 / 96.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 99.36 | **94.97** | 81.8 / 96.0 / 104.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `774`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$264,415.18` vs AEMO Baseline `A$197,160.01` (**+67,255.17**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$258,441.84` vs AEMO Baseline `A$192,152.45` (**+66,289.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,365.82` vs AEMO Baseline `A$7,047.49` (**-681.67**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$230,061.90` (`250.7 MWh`) vs AEMO Baseline `A$204,524.00` (`538.6 MWh`) (**+25,537.89**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.84 | 11.36 | -4.0% |
| QLD1 | 12.23 | 10.28 | -15.9% |
| SA1 | 25.84 | 16.64 | -35.6% |
| TAS1 | 11.88 | 9.56 | -19.6% |
| VIC1 | 13.32 | 10.60 | -20.4% |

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
