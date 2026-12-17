# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T11:15:00+11:00`
- **Published (Sydney):** `2026-12-17T11:08:51.697340+11:00` (**`+69s`** before interval start)
- **SHA-256 Digest:** `a194d4de891e1a4fd1f0294d96082e3364be94070fc3fb4ff920bafed1c4bc16`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1115.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 104.85 | **107.92** | 94.6 / 108.2 / 120.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 85.33 | **86.59** | 76.6 / 86.5 / 97.0 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **-4.61** | -11.9 / -4.1 / 0.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-7.62** | -11.6 / -7.6 / -3.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.99 | **-8.52** | -17.9 / -7.5 / -2.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2211` (`v3`: 825 · `v4`: 1386)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,128,952.55` vs AEMO Baseline `A$935,849.67` (**+193,102.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,112,517.01` vs AEMO Baseline `A$918,902.23` (**+193,614.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,269.68` vs AEMO Baseline `A$33,029.30` (**-4,759.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,131,262.91` (`271.4 MWh`) vs AEMO Baseline `A$930,095.11` (`247.7 MWh`) (**+201,167.80**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.12 | 11.17 | -30.7% |
| QLD1 | 13.69 | 10.09 | -26.3% |
| SA1 | 47.03 | 39.65 | -15.7% |
| TAS1 | 14.62 | 12.27 | -16.0% |
| VIC1 | 16.44 | 13.20 | -19.7% |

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
