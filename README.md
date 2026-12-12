# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T21:20:00+11:00`
- **Published (Sydney):** `2026-12-12T21:12:18.973945+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `a98146fe6fada0b17d2bb71efcca277dffb6f2b57bc68e4bdd87da271250e991`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-2120.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 275.85 | **275.69** | 246.2 / 275.0 / 307.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 231.73 | **250.87** | 227.8 / 249.2 / 278.5 | +0.0 MW | +0.0 MW |
| **SA1** | 256.36 | **280.70** | 252.2 / 277.2 / 319.9 | -100.0 MW | +0.0 MW |
| **TAS1** | 227.53 | **224.16** | 178.7 / 226.2 / 263.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 259.94 | **269.18** | 243.7 / 267.8 / 298.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1245` (`v3`: 825 · `v4`: 420)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$488,348.50` vs AEMO Baseline `A$405,831.41` (**+82,517.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$478,236.64` vs AEMO Baseline `A$396,205.01` (**+82,031.63**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$12,397.27` vs AEMO Baseline `A$13,870.94` (**-1,473.66**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$489,672.83` (`494.7 MWh`) vs AEMO Baseline `A$374,248.42` (`369.5 MWh`) (**+115,424.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.47 | 11.45 | -15.0% |
| QLD1 | 14.59 | 10.99 | -24.7% |
| SA1 | 29.00 | 20.81 | -28.2% |
| TAS1 | 14.34 | 12.07 | -15.8% |
| VIC1 | 18.43 | 14.50 | -21.3% |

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
