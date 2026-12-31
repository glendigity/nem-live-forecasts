# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T19:50:00+11:00`
- **Published (Sydney):** `2026-12-31T19:42:08.313006+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `ffd05d4c6f0fd2f52dfb92d2fb89d7d7a1bb482e881dfac92f886a7db47437cb`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1950.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.12 | **83.45** | 74.5 / 83.0 / 93.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 113.93 | **113.06** | 102.0 / 113.3 / 123.3 | +0.0 MW | +0.0 MW |
| **SA1** | 28.96 | **43.39** | 26.6 / 42.1 / 63.8 | -100.0 MW | +0.0 MW |
| **TAS1** | 0.01 | **16.47** | -1.7 / 14.7 / 39.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **10.47** | -0.8 / 8.4 / 27.9 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6145` (`v3`: 825 · `v4`: 1516 · `v5`: 3804)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,455,780.61` vs AEMO Baseline `A$2,041,211.85` (**+414,568.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,409,728.51` vs AEMO Baseline `A$1,998,080.35` (**+411,648.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,687.15` vs AEMO Baseline `A$70,545.21` (**-8,858.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,484,831.69` (`899.2 MWh`) vs AEMO Baseline `A$2,085,806.87` (`898.7 MWh`) (**+399,024.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.98 | 9.26 | -22.7% |
| QLD1 | 10.97 | 8.18 | -25.4% |
| SA1 | 26.78 | 21.78 | -18.7% |
| TAS1 | 19.66 | 13.66 | -30.5% |
| VIC1 | 22.85 | 16.42 | -28.1% |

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
