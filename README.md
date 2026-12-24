# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T20:40:00+11:00`
- **Published (Sydney):** `2026-12-24T20:32:21.797411+11:00` (**`+159s`** before interval start)
- **SHA-256 Digest:** `f67cf3434f5bea5edb7e6a47eec93b44ee3ba012f576228ac8b8248709c547a5`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-2040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.98 | **65.77** | 58.3 / 65.8 / 73.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **67.66** | 60.6 / 67.4 / 75.5 | +0.0 MW | +0.0 MW |
| **SA1** | 37.68 | **36.05** | 26.1 / 36.5 / 44.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 22.41 | **24.16** | 14.4 / 23.7 / 35.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **19.42** | 4.0 / 18.4 / 37.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4260` (`v3`: 825 · `v4`: 1516 · `v5`: 1919)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,875,407.47` vs AEMO Baseline `A$1,576,720.52` (**+298,686.95**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,843,529.20` vs AEMO Baseline `A$1,545,712.19` (**+297,817.01**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,233.90` vs AEMO Baseline `A$52,387.62` (**-6,153.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,892,929.32` (`793.0 MWh`) vs AEMO Baseline `A$1,591,531.54` (`642.9 MWh`) (**+301,397.78**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.42 | 9.91 | -26.2% |
| QLD1 | 11.55 | 8.58 | -25.7% |
| SA1 | 32.13 | 26.61 | -17.2% |
| TAS1 | 19.45 | 13.81 | -29.0% |
| VIC1 | 25.16 | 18.07 | -28.2% |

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
