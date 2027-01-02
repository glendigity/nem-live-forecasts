# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-03T03:00:00+11:00`
- **Published (Sydney):** `2027-01-03T02:52:11.009994+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `0cfcb974e1cf0d69c5e44b93c66724534320b31cddafe94b3eeeb10ccfb9a7b4`
- **DigiCert Timestamp Proof:** `receipts/20270103/seal-20270103-0300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 96.90 | **93.07** | 81.7 / 93.4 / 104.0 | +100.0 MW | +0.0 MW |
| **QLD1** | 75.83 | **77.84** | 68.8 / 77.8 / 87.0 | +0.0 MW | +0.0 MW |
| **SA1** | 95.31 | **98.15** | 87.0 / 97.4 / 111.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 86.86 | **85.99** | 77.1 / 86.0 / 94.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 94.31 | **95.00** | 84.9 / 94.7 / 106.1 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-03 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6741` (`v3`: 825 · `v4`: 1516 · `v5`: 4400)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,653,631.25` vs AEMO Baseline `A$2,149,765.29` (**+503,865.96**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,603,640.25` vs AEMO Baseline `A$2,103,726.62` (**+499,913.63**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,969.62` vs AEMO Baseline `A$75,202.22` (**-9,232.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,681,715.79` (`621.5 MWh`) vs AEMO Baseline `A$2,206,018.58` (`831.6 MWh`) (**+475,697.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.46 | 8.88 | -22.5% |
| QLD1 | 10.48 | 7.82 | -25.4% |
| SA1 | 25.96 | 21.24 | -18.2% |
| TAS1 | 18.82 | 13.16 | -30.0% |
| VIC1 | 21.71 | 15.46 | -28.8% |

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
