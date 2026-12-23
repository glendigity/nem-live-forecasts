# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T05:00:00+11:00`
- **Published (Sydney):** `2026-12-24T04:52:33.986253+11:00` (**`+147s`** before interval start)
- **SHA-256 Digest:** `576a0718b5133a29f7840aa769981bdca98acb4fc9ad916ddf6df7d17dc368e0`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-0500.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **100.21** | 92.5 / 100.4 / 107.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.08 | **105.80** | 98.0 / 105.5 / 114.4 | +0.0 MW | +0.0 MW |
| **SA1** | 40.76 | **39.30** | 32.6 / 39.3 / 45.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 101.10 | **59.93** | 26.0 / 62.3 / 88.2 | +100.0 MW | +100.0 MW |
| **VIC1** | 0.01 | **-0.18** | -3.9 / -0.3 / 3.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4082` (`v3`: 825 · `v4`: 1516 · `v5`: 1741)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,854,741.92` vs AEMO Baseline `A$1,554,550.35` (**+300,191.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,824,186.25` vs AEMO Baseline `A$1,524,335.08` (**+299,851.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,179.96` vs AEMO Baseline `A$51,286.66` (**-6,106.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,860,795.74` (`465.8 MWh`) vs AEMO Baseline `A$1,570,817.95` (`395.0 MWh`) (**+289,977.79**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.51 | 9.92 | -26.6% |
| QLD1 | 11.61 | 8.64 | -25.5% |
| SA1 | 33.01 | 27.27 | -17.4% |
| TAS1 | 19.41 | 13.76 | -29.1% |
| VIC1 | 25.71 | 18.42 | -28.3% |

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
