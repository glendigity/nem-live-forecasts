# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T05:00:00+11:00`
- **Published (Sydney):** `2026-12-17T04:52:08.817890+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `bfc8e3837a7384b591edaeac5fe81daad79e8f3b2d09e2b6952b02d8db29cb87`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0500.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.01 | **118.08** | 105.7 / 118.8 / 128.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 109.27 | **109.98** | 100.0 / 110.1 / 119.5 | +0.0 MW | +0.0 MW |
| **SA1** | 91.63 | **100.79** | 84.4 / 99.5 / 120.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 65.63 | **76.25** | 60.5 / 74.8 / 96.2 | +0.0 MW | -100.0 MW |
| **VIC1** | 26.73 | **45.27** | 24.6 / 42.1 / 73.9 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2134` (`v3`: 825 · `v4`: 1309)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,115,977.50` vs AEMO Baseline `A$904,021.28` (**+211,956.22**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,100,031.97` vs AEMO Baseline `A$887,883.02` (**+212,148.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$26,227.26` vs AEMO Baseline `A$30,806.90` (**-4,579.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,115,284.30` (`384.8 MWh`) vs AEMO Baseline `A$927,771.31` (`590.2 MWh`) (**+187,512.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.19 | 11.22 | -30.7% |
| QLD1 | 13.71 | 10.09 | -26.4% |
| SA1 | 48.14 | 40.54 | -15.8% |
| TAS1 | 14.67 | 12.19 | -16.9% |
| VIC1 | 16.76 | 13.42 | -20.0% |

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
