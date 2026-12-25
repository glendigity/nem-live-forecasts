# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T09:20:00+11:00`
- **Published (Sydney):** `2026-12-26T09:12:50.793399+11:00` (**`+130s`** before interval start)
- **SHA-256 Digest:** `cb8a0250c2c4b1a66988b4eee28e642d8a79956a968648e1960deb4938e9e07a`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0920.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -5.95 | **10.96** | -0.2 / 9.3 / 27.0 | +0.0 MW | +0.0 MW |
| **QLD1** | -5.00 | **-6.11** | -9.7 / -6.0 / -2.8 | +0.0 MW | +0.0 MW |
| **SA1** | -20.00 | **10.21** | -13.3 / 7.7 / 40.6 | +100.0 MW | +0.0 MW |
| **TAS1** | 0.10 | **-25.23** | -45.3 / -25.0 / -4.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-26.49** | -38.3 / -25.3 / -18.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4682` (`v3`: 825 · `v4`: 1516 · `v5`: 2341)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,931,169.59` vs AEMO Baseline `A$1,610,028.57` (**+321,141.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,897,366.44` vs AEMO Baseline `A$1,577,394.75` (**+319,971.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,275.75` vs AEMO Baseline `A$54,403.43` (**-6,127.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,945,493.28` (`428.5 MWh`) vs AEMO Baseline `A$1,631,812.95` (`452.7 MWh`) (**+313,680.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.93 | 9.66 | -25.3% |
| QLD1 | 10.96 | 8.17 | -25.5% |
| SA1 | 29.71 | 24.66 | -17.0% |
| TAS1 | 19.30 | 13.56 | -29.7% |
| VIC1 | 23.98 | 17.19 | -28.3% |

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
