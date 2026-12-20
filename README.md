# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T21:20:00+11:00`
- **Published (Sydney):** `2026-12-20T21:12:16.334713+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `8a2c737dc346439bc21c8b309583a647d4ca6c56b91c2d5ff9801fc0a0bdb895`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-2120.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 91.11 | **86.12** | 79.8 / 86.4 / 91.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.51 | **80.17** | 75.0 / 80.0 / 85.7 | +0.0 MW | +0.0 MW |
| **SA1** | 123.49 | **117.73** | 102.1 / 117.9 / 132.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 104.79 | **100.44** | 88.7 / 100.8 / 111.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 111.00 | **106.85** | 96.0 / 107.0 / 117.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3160` (`v3`: 825 · `v4`: 1516 · `v5`: 819)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,349,603.73` vs AEMO Baseline `A$1,101,928.82` (**+247,674.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,326,623.36` vs AEMO Baseline `A$1,078,877.93` (**+247,745.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$35,853.81` vs AEMO Baseline `A$41,250.41` (**-5,396.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,364,504.15` (`564.7 MWh`) vs AEMO Baseline `A$1,129,813.64` (`611.5 MWh`) (**+234,690.51**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.08 | 10.79 | -28.5% |
| QLD1 | 13.01 | 9.67 | -25.7% |
| SA1 | 35.71 | 30.03 | -15.9% |
| TAS1 | 15.27 | 11.89 | -22.1% |
| VIC1 | 16.29 | 12.53 | -23.1% |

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
