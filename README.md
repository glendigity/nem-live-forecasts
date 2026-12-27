# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T00:25:00+11:00`
- **Published (Sydney):** `2026-12-28T00:17:11.240400+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `58299b2c7f49da7d934d567a9c0699659c5762846b072d575d390263076b519e`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0025.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.36 | **111.07** | 102.3 / 111.6 / 118.6 | +100.0 MW | +0.0 MW |
| **QLD1** | 102.40 | **103.63** | 96.5 / 103.6 / 110.9 | +100.0 MW | +0.0 MW |
| **SA1** | 114.82 | **118.20** | 104.3 / 117.1 / 135.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 107.13 | **103.61** | 94.8 / 104.0 / 111.2 | +0.0 MW | +100.0 MW |
| **VIC1** | 114.88 | **112.43** | 102.9 / 112.4 / 122.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5112` (`v3`: 825 · `v4`: 1516 · `v5`: 2771)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,047,997.96` vs AEMO Baseline `A$1,691,913.93` (**+356,084.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,010,655.82` vs AEMO Baseline `A$1,656,425.75` (**+354,230.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,641.46` vs AEMO Baseline `A$57,176.76` (**-6,535.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,086,207.30` (`741.5 MWh`) vs AEMO Baseline `A$1,742,182.00` (`783.7 MWh`) (**+344,025.30**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.54 | 9.44 | -24.7% |
| QLD1 | 10.64 | 7.98 | -25.0% |
| SA1 | 27.92 | 23.17 | -17.0% |
| TAS1 | 19.01 | 13.19 | -30.6% |
| VIC1 | 22.62 | 16.31 | -27.9% |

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
