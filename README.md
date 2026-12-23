# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T21:40:00+11:00`
- **Published (Sydney):** `2026-12-23T21:32:29.520752+11:00` (**`+151s`** before interval start)
- **SHA-256 Digest:** `8cdbb1904b80b223d22b46d732d6e0872498b5f0fb4f8f7449e529e3cadc2606`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-2140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.42 | **79.51** | 72.7 / 79.5 / 86.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 89.88 | **92.29** | 83.7 / 91.8 / 102.2 | +0.0 MW | +0.0 MW |
| **SA1** | 24.74 | **23.88** | 18.5 / 24.0 / 28.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 101.10 | **62.77** | 27.8 / 64.9 / 93.3 | +100.0 MW | +100.0 MW |
| **VIC1** | -6.10 | **-4.01** | -8.7 / -4.4 / 1.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3999` (`v3`: 825 · `v4`: 1516 · `v5`: 1658)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,832,062.77` vs AEMO Baseline `A$1,537,957.46` (**+294,105.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,801,846.31` vs AEMO Baseline `A$1,507,983.86` (**+293,862.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,917.09` vs AEMO Baseline `A$51,010.20` (**-6,093.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,856,742.10` (`755.0 MWh`) vs AEMO Baseline `A$1,566,488.10` (`657.2 MWh`) (**+290,254.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.70 | 10.06 | -26.5% |
| QLD1 | 11.75 | 8.74 | -25.6% |
| SA1 | 33.63 | 27.75 | -17.5% |
| TAS1 | 18.36 | 13.83 | -24.6% |
| VIC1 | 26.22 | 18.78 | -28.4% |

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
