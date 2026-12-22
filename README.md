# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T18:25:00+11:00`
- **Published (Sydney):** `2026-12-22T18:17:29.573601+11:00` (**`+151s`** before interval start)
- **SHA-256 Digest:** `7e0f44e2f5ad9fce4c62a326d8d3f62b51e6d28cad01e3dbd46dbc3d0a63f7df`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1825.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 123.38 | **120.16** | 106.2 / 120.6 / 132.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 106.93 | **108.86** | 98.5 / 108.7 / 119.9 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **5.60** | -10.2 / -0.3 / 42.0 | -100.0 MW | +0.0 MW |
| **TAS1** | 73.18 | **101.10** | 52.3 / 99.0 / 159.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -135.00 | **235.18** | 4.1 / 138.3 / 627.5 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3681` (`v3`: 825 · `v4`: 1516 · `v5`: 1340)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,638,717.67` vs AEMO Baseline `A$1,357,056.06` (**+281,661.61**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,611,245.11` vs AEMO Baseline `A$1,329,533.58` (**+281,711.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$41,688.45` vs AEMO Baseline `A$47,685.15` (**-5,996.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,696,578.28` (`770.4 MWh`) vs AEMO Baseline `A$1,416,007.21` (`753.9 MWh`) (**+280,571.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.13 | 10.24 | -27.5% |
| QLD1 | 12.08 | 8.98 | -25.7% |
| SA1 | 35.34 | 29.14 | -17.5% |
| TAS1 | 17.51 | 13.59 | -22.4% |
| VIC1 | 22.05 | 16.30 | -26.1% |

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
