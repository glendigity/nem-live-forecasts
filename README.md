# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T13:35:00+11:00`
- **Published (Sydney):** `2026-12-29T13:27:09.486892+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `a9f1ea1361506fdea23d4764d1c66ecf74cb55aa45d2814a8ab97721f2b38b7b`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1335.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.62 | **86.65** | 74.5 / 86.3 / 100.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 75.94 | **81.83** | 70.7 / 80.9 / 96.3 | -100.0 MW | +0.0 MW |
| **SA1** | -21.01 | **-24.37** | -39.5 / -23.4 / -12.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 50.10 | **61.41** | 40.1 / 57.5 / 96.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -42.71 | **119.65** | 6.8 / 96.9 / 271.9 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5538` (`v3`: 825 · `v4`: 1516 · `v5`: 3197)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,212,365.75` vs AEMO Baseline `A$1,840,329.44` (**+372,036.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,171,817.44` vs AEMO Baseline `A$1,802,288.36` (**+369,529.08**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$53,426.35` vs AEMO Baseline `A$60,979.44` (**-7,553.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,218,591.82` (`355.0 MWh`) vs AEMO Baseline `A$1,851,099.26` (`243.2 MWh`) (**+367,492.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.19 | 9.27 | -24.0% |
| QLD1 | 10.41 | 7.87 | -24.4% |
| SA1 | 27.88 | 22.52 | -19.2% |
| TAS1 | 19.18 | 13.25 | -30.9% |
| VIC1 | 22.56 | 16.18 | -28.3% |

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
