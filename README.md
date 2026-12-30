# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T11:50:00+11:00`
- **Published (Sydney):** `2026-12-30T11:42:07.487909+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `74587833ab537bf58597a5e0953c1e5e485a64bfe7ca6fa65156b476def10a04`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1150.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 90.95 | **97.11** | 85.3 / 96.1 / 112.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 80.90 | **83.88** | 75.5 / 83.0 / 95.2 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-8.47** | -14.0 / -8.3 / -3.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-7.82** | -12.9 / -8.1 / -1.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -12.11 | **-10.20** | -16.6 / -10.5 / -2.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5787` (`v3`: 825 · `v4`: 1516 · `v5`: 3446)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,335,583.71` vs AEMO Baseline `A$1,943,876.18` (**+391,707.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,642.73` vs AEMO Baseline `A$1,903,636.06` (**+389,006.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,914.98` vs AEMO Baseline `A$65,519.20` (**-8,604.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,337,131.22` (`275.5 MWh`) vs AEMO Baseline `A$1,953,673.29` (`233.0 MWh`) (**+383,457.93**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.07 | 9.25 | -23.4% |
| QLD1 | 10.73 | 8.05 | -25.0% |
| SA1 | 27.47 | 22.21 | -19.2% |
| TAS1 | 20.08 | 13.74 | -31.6% |
| VIC1 | 23.66 | 17.00 | -28.1% |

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
