# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T19:35:00+11:00`
- **Published (Sydney):** `2026-12-28T19:27:09.933654+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `4f07a73b82fd7b76d9ca7ae314335baf5a31857cb2e5bb91dc245b7724442815`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-1935.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 130.31 | **132.45** | 120.8 / 131.8 / 146.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 220.00 | **251.20** | 190.3 / 243.4 / 336.4 | +100.0 MW | +0.0 MW |
| **SA1** | 127.50 | **146.82** | 127.0 / 143.3 / 178.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 107.53 | **110.92** | 101.7 / 110.2 / 122.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 122.46 | **137.80** | 119.5 / 135.6 / 163.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5327` (`v3`: 825 · `v4`: 1516 · `v5`: 2986)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,109,131.36` vs AEMO Baseline `A$1,743,359.84` (**+365,771.52**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,070,100.89` vs AEMO Baseline `A$1,706,620.19` (**+363,480.71**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,947.53` vs AEMO Baseline `A$59,086.27` (**-7,138.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,141,747.47` (`634.6 MWh`) vs AEMO Baseline `A$1,779,790.88` (`616.5 MWh`) (**+361,956.58**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.36 | 9.38 | -24.1% |
| QLD1 | 10.47 | 7.87 | -24.8% |
| SA1 | 28.19 | 22.76 | -19.3% |
| TAS1 | 18.66 | 12.99 | -30.4% |
| VIC1 | 22.17 | 15.96 | -28.0% |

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
