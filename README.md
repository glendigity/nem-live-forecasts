# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T21:25:00+11:00`
- **Published (Sydney):** `2026-12-10T21:17:08.916851+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `fd1ffb0d75f479afac318bd4f070b7153a22eeb51f1fc97a1bb9207209790a3f`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-2125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 156.95 | **166.21** | 149.2 / 165.4 / 186.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 162.81 | **191.33** | 169.1 / 188.3 / 222.3 | +0.0 MW | +0.0 MW |
| **SA1** | 116.00 | **126.28** | 115.1 / 124.5 / 143.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 85.42 | **87.26** | 82.6 / 87.0 / 93.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 96.20 | **101.50** | 93.3 / 100.7 / 112.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `684`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$188,880.30` vs AEMO Baseline `A$160,464.96` (**+28,415.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$183,499.68` vs AEMO Baseline `A$155,824.07` (**+27,675.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$5,877.69` vs AEMO Baseline `A$6,520.81` (**-643.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$238,828.29` (`860.1 MWh`) vs AEMO Baseline `A$205,087.75` (`802.6 MWh`) (**+33,740.53**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.48 | 11.05 | -3.7% |
| QLD1 | 11.45 | 9.74 | -14.9% |
| SA1 | 27.48 | 17.59 | -36.0% |
| TAS1 | 12.37 | 9.77 | -21.0% |
| VIC1 | 13.76 | 10.82 | -21.4% |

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
