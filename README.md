# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T16:40:00+11:00`
- **Published (Sydney):** `2026-12-29T16:32:43.904146+11:00` (**`+137s`** before interval start)
- **SHA-256 Digest:** `26edeb1becc3003cb1f7961d0abe09b37f5a14e09b24bdc04419201d474482fe`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1640.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.39 | **111.95** | 96.7 / 111.0 / 130.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 92.52 | **112.87** | 93.9 / 110.2 / 140.7 | -100.0 MW | -100.0 MW |
| **SA1** | -39.02 | **-56.08** | -83.5 / -53.5 / -36.3 | -100.0 MW | +0.0 MW |
| **TAS1** | 50.11 | **92.98** | 51.2 / 87.7 / 152.5 | +100.0 MW | -100.0 MW |
| **VIC1** | 51.97 | **83.81** | 39.8 / 76.8 / 148.5 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5574` (`v3`: 825 · `v4`: 1516 · `v5`: 3233)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,230,044.75` vs AEMO Baseline `A$1,853,063.74` (**+376,981.01**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,188,888.60` vs AEMO Baseline `A$1,814,324.85` (**+374,563.75**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$54,235.90` vs AEMO Baseline `A$61,808.92` (**-7,573.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,249,737.20` (`530.8 MWh`) vs AEMO Baseline `A$1,876,179.27` (`599.8 MWh`) (**+373,557.93**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.16 | 9.26 | -23.9% |
| QLD1 | 10.50 | 7.92 | -24.5% |
| SA1 | 27.79 | 22.45 | -19.2% |
| TAS1 | 19.33 | 13.35 | -30.9% |
| VIC1 | 23.11 | 16.56 | -28.3% |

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
