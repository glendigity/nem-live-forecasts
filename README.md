# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T10:40:00+11:00`
- **Published (Sydney):** `2026-12-19T10:32:10.137886+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `705b79ac76e1230be7500586c0e8ad79996374e758f7af877a96d0215583c51c`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.01 | **86.55** | 74.9 / 85.3 / 102.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 68.50 | **68.62** | 60.0 / 68.3 / 78.3 | +0.0 MW | +0.0 MW |
| **SA1** | -20.00 | **-23.37** | -39.8 / -21.9 / -11.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -46.97 | **-44.83** | -60.5 / -46.2 / -24.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-43.89** | -56.7 / -44.1 / -30.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2762` (`v3`: 825 · `v4`: 1516 · `v5`: 421)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,245,873.60` vs AEMO Baseline `A$1,024,180.93` (**+221,692.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,225,946.48` vs AEMO Baseline `A$1,003,979.14` (**+221,967.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,933.99` vs AEMO Baseline `A$36,890.42` (**-4,956.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,246,084.12` (`141.5 MWh`) vs AEMO Baseline `A$1,026,014.48` (`108.5 MWh`) (**+220,069.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.11 | 11.23 | -30.3% |
| QLD1 | 14.02 | 10.27 | -26.8% |
| SA1 | 39.45 | 33.22 | -15.8% |
| TAS1 | 15.13 | 11.96 | -20.9% |
| VIC1 | 15.50 | 12.64 | -18.5% |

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
