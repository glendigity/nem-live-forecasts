# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T19:00:00+11:00`
- **Published (Sydney):** `2026-12-29T18:53:17.142841+11:00` (**`+103s`** before interval start)
- **SHA-256 Digest:** `e4172909c26660eafd90267ad0f49fad1a418416f75b53b2a9295a51da2a3d3f`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1900.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.00 | **133.81** | 115.4 / 133.2 / 154.7 | +100.0 MW | +0.0 MW |
| **QLD1** | 229.00 | **247.27** | 199.5 / 243.7 / 307.3 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-18.16** | -50.0 / -16.5 / 9.4 | -100.0 MW | +0.0 MW |
| **TAS1** | -77.79 | **64.54** | -19.5 / 56.0 / 158.4 | +100.0 MW | -100.0 MW |
| **VIC1** | -72.60 | **45.42** | -6.3 / 43.5 / 92.1 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5596` (`v3`: 825 · `v4`: 1516 · `v5`: 3255)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,275,765.85` vs AEMO Baseline `A$1,889,612.73` (**+386,153.12**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,234,076.36` vs AEMO Baseline `A$1,850,465.50` (**+383,610.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,099.35` vs AEMO Baseline `A$62,743.54` (**-7,644.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,286,854.88` (`571.0 MWh`) vs AEMO Baseline `A$1,918,361.66` (`641.8 MWh`) (**+368,493.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.20 | 9.30 | -23.7% |
| QLD1 | 10.66 | 7.99 | -25.1% |
| SA1 | 27.76 | 22.42 | -19.2% |
| TAS1 | 19.49 | 13.57 | -30.4% |
| VIC1 | 23.74 | 17.25 | -27.4% |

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
