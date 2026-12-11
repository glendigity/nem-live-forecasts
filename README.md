# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T21:40:00+11:00`
- **Published (Sydney):** `2026-12-11T21:32:07.954118+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `f6ea8e8a8ae0fecd1b38a161679cfe54de1f9869b12b60eaa393d58b686c1137`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-2140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 175.47 | **186.68** | 166.7 / 185.0 / 211.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 173.97 | **197.09** | 177.2 / 195.1 / 222.2 | +0.0 MW | +0.0 MW |
| **SA1** | 119.65 | **139.41** | 121.6 / 137.2 / 163.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 80.22 | **90.32** | 76.9 / 88.9 / 108.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 86.29 | **97.81** | 82.9 / 96.6 / 115.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-11 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `971` (`v3`: 825 · `v4`: 146)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$366,056.90` vs AEMO Baseline `A$258,591.54` (**+107,465.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$357,973.26` vs AEMO Baseline `A$250,987.55` (**+106,985.71**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$8,858.44` vs AEMO Baseline `A$9,667.89` (**-809.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$355,480.35` (`463.6 MWh`) vs AEMO Baseline `A$291,233.59` (`673.5 MWh`) (**+64,246.77**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.64 | 11.33 | -10.3% |
| QLD1 | 13.46 | 10.67 | -20.7% |
| SA1 | 25.39 | 17.12 | -32.6% |
| TAS1 | 13.02 | 10.22 | -21.5% |
| VIC1 | 17.10 | 12.77 | -25.4% |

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
