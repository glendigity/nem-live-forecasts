# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T04:35:00+11:00`
- **Published (Sydney):** `2026-12-18T04:27:52.312105+11:00` (**`+128s`** before interval start)
- **SHA-256 Digest:** `0ae641e6e06e6016900cfdaf67b00ebf2b84421b839056321d798a95f0f178f4`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0435.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 108.79 | **109.01** | 100.5 / 108.9 / 118.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 107.86 | **112.44** | 104.5 / 112.1 / 121.6 | +0.0 MW | +0.0 MW |
| **SA1** | 66.39 | **67.64** | 57.9 / 67.5 / 77.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 32.63 | **36.97** | 27.6 / 35.4 / 51.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **5.27** | -2.2 / 3.9 / 16.9 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2410` (`v3`: 825 · `v4`: 1516 · `v5`: 69)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,177,323.42` vs AEMO Baseline `A$944,015.12` (**+233,308.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,159,571.30` vs AEMO Baseline `A$925,994.87` (**+233,576.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,642.19` vs AEMO Baseline `A$34,462.03` (**-4,819.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,155,623.65` (`179.7 MWh`) vs AEMO Baseline `A$948,397.37` (`417.4 MWh`) (**+207,226.28**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.68 | 11.41 | -31.6% |
| QLD1 | 14.59 | 10.70 | -26.7% |
| SA1 | 43.77 | 36.83 | -15.9% |
| TAS1 | 15.71 | 12.12 | -22.8% |
| VIC1 | 15.97 | 12.86 | -19.5% |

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
