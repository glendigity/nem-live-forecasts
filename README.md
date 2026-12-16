# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T01:20:00+11:00`
- **Published (Sydney):** `2026-12-17T01:12:10.075923+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `088128054f77873735753711c86e631c42cde9e09ec3408cc3362c9eccb7abb6`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0120.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.00 | **121.08** | 111.9 / 121.4 / 129.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 109.20 | **112.97** | 105.2 / 112.9 / 120.9 | +0.0 MW | +0.0 MW |
| **SA1** | 130.44 | **131.55** | 120.0 / 131.0 / 144.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 105.51 | **103.22** | 95.7 / 103.4 / 110.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 117.96 | **114.13** | 105.4 / 114.2 / 122.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2094` (`v3`: 825 · `v4`: 1269)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,117,634.19` vs AEMO Baseline `A$911,837.28` (**+205,796.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,101,713.66` vs AEMO Baseline `A$895,807.34` (**+205,906.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$25,896.57` vs AEMO Baseline `A$30,477.71` (**-4,581.14**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,114,657.33` (`361.8 MWh`) vs AEMO Baseline `A$925,620.25` (`490.4 MWh`) (**+189,037.08**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.38 | 11.37 | -30.6% |
| QLD1 | 13.92 | 10.24 | -26.4% |
| SA1 | 48.92 | 41.24 | -15.7% |
| TAS1 | 14.87 | 12.35 | -17.0% |
| VIC1 | 16.92 | 13.54 | -20.0% |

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
