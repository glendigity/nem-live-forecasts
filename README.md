# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T18:45:00+11:00`
- **Published (Sydney):** `2026-12-18T18:37:08.514588+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `616b3ce9219bbe715347942080649ce78e8e8b4388416f2cb509992a2036fb7f`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1845.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 93.10 | **86.50** | 67.5 / 87.5 / 102.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 139.50 | **157.39** | 139.5 / 156.2 / 178.5 | +0.0 MW | +0.0 MW |
| **SA1** | -7.01 | **-7.67** | -14.9 / -7.3 / -2.0 | +0.0 MW | -100.0 MW |
| **TAS1** | -15.43 | **-11.34** | -24.4 / -13.0 / 7.2 | -100.0 MW | -100.0 MW |
| **VIC1** | -16.43 | **-17.71** | -27.1 / -17.4 / -9.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2578` (`v3`: 825 · `v4`: 1516 · `v5`: 237)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,206,427.42` vs AEMO Baseline `A$971,777.84` (**+234,649.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,187,476.32` vs AEMO Baseline `A$952,569.00` (**+234,907.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,144.59` vs AEMO Baseline `A$36,025.09` (**-4,880.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,199,919.21` (`517.9 MWh`) vs AEMO Baseline `A$979,496.79` (`633.7 MWh`) (**+220,422.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.43 | 11.48 | -30.1% |
| QLD1 | 14.61 | 10.62 | -27.3% |
| SA1 | 41.53 | 35.01 | -15.7% |
| TAS1 | 15.52 | 12.12 | -21.9% |
| VIC1 | 15.53 | 12.60 | -18.8% |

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
