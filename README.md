# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T17:10:00+11:00`
- **Published (Sydney):** `2026-12-31T17:02:38.238696+11:00` (**`+142s`** before interval start)
- **SHA-256 Digest:** `fbd3bd5216651db1b486dc42361ec5aa98cc48e6cd743168e669313b2e9c0e92`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1710.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 104.65 | **104.33** | 93.4 / 104.5 / 114.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **112.29** | 99.5 / 111.1 / 128.6 | +0.0 MW | +0.0 MW |
| **SA1** | -85.02 | **-75.08** | -101.4 / -75.6 / -46.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -53.54 | **-30.55** | -58.8 / -30.8 / -0.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -50.11 | **-28.29** | -52.0 / -28.6 / -3.5 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6118` (`v3`: 825 · `v4`: 1516 · `v5`: 3777)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,441,473.86` vs AEMO Baseline `A$2,038,690.40` (**+402,783.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,395,701.44` vs AEMO Baseline `A$1,995,709.16` (**+399,992.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,531.49` vs AEMO Baseline `A$70,380.57` (**-8,849.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,474,831.49` (`858.8 MWh`) vs AEMO Baseline `A$2,077,283.56` (`860.5 MWh`) (**+397,547.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.96 | 9.24 | -22.8% |
| QLD1 | 10.98 | 8.18 | -25.5% |
| SA1 | 26.76 | 21.78 | -18.6% |
| TAS1 | 19.70 | 13.66 | -30.6% |
| VIC1 | 22.90 | 16.45 | -28.2% |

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
