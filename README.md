# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T04:50:00+11:00`
- **Published (Sydney):** `2026-12-29T04:42:11.844244+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `5612764a827524dece12a7acc48ad536d1183dd9b7ea7b14e71f73ae5dac6194`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0450.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.01 | **106.90** | 99.0 / 107.1 / 114.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **105.93** | 98.2 / 105.6 / 114.5 | +0.0 MW | +0.0 MW |
| **SA1** | 41.60 | **39.80** | 32.6 / 40.0 / 46.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.01 | **0.98** | -6.0 / -0.9 / 14.5 | -100.0 MW | -100.0 MW |
| **VIC1** | 0.01 | **-0.07** | -3.7 / -0.3 / 4.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5440` (`v3`: 825 · `v4`: 1516 · `v5`: 3099)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,190,563.65` vs AEMO Baseline `A$1,814,071.07` (**+376,492.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150,703.57` vs AEMO Baseline `A$1,776,667.42` (**+374,036.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,223.25` vs AEMO Baseline `A$59,535.13` (**-7,311.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,175,996.57` (`35.7 MWh`) vs AEMO Baseline `A$1,813,969.31` (`80.2 MWh`) (**+362,027.26**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.29 | 9.33 | -24.1% |
| QLD1 | 10.49 | 7.92 | -24.5% |
| SA1 | 27.89 | 22.50 | -19.3% |
| TAS1 | 18.56 | 12.94 | -30.3% |
| VIC1 | 22.13 | 15.95 | -27.9% |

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
