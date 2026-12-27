# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T09:10:00+11:00`
- **Published (Sydney):** `2026-12-28T09:02:24.738349+11:00` (**`+156s`** before interval start)
- **SHA-256 Digest:** `a7f7bcb8f0115ec098b65cbcb6cb54aec5750784361e364e700c93aed21d89bf`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0910.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 40.51 | **46.37** | 37.7 / 45.9 / 56.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 35.81 | **33.92** | 24.9 / 33.9 / 43.2 | +0.0 MW | +0.0 MW |
| **SA1** | -20.00 | **-3.54** | -19.1 / -6.0 / 19.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 55.20 | **56.68** | 51.2 / 56.4 / 63.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 30.75 | **28.72** | 20.3 / 28.9 / 36.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5209` (`v3`: 825 · `v4`: 1516 · `v5`: 2868)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,123,250.88` vs AEMO Baseline `A$1,744,111.75` (**+379,139.13**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,085,143.71` vs AEMO Baseline `A$1,708,073.58` (**+377,070.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,084.69` vs AEMO Baseline `A$58,200.53` (**-7,115.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,131,062.37` (`95.6 MWh`) vs AEMO Baseline `A$1,764,507.85` (`337.7 MWh`) (**+366,554.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.49 | 9.40 | -24.7% |
| QLD1 | 10.56 | 7.94 | -24.9% |
| SA1 | 27.71 | 22.91 | -17.3% |
| TAS1 | 18.88 | 13.11 | -30.6% |
| VIC1 | 22.48 | 16.16 | -28.1% |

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
