# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T05:10:00+11:00`
- **Published (Sydney):** `2026-12-25T05:02:09.693493+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `a8e4c862d4ecc429f2f0fa8bc3194ffe96a9fa0e50253bb3c2cfa55a1d967201`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0510.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.54 | **63.85** | 56.2 / 64.1 / 71.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **64.43** | 57.4 / 64.5 / 71.3 | +0.0 MW | +0.0 MW |
| **SA1** | 32.56 | **30.48** | 24.2 / 30.6 / 36.2 | +100.0 MW | +100.0 MW |
| **TAS1** | 15.93 | **12.30** | 5.0 / 12.6 / 18.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **14.16** | 8.0 / 14.0 / 20.8 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4357` (`v3`: 825 · `v4`: 1516 · `v5`: 2016)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,886,881.02` vs AEMO Baseline `A$1,579,722.56` (**+307,158.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,854,692.95` vs AEMO Baseline `A$1,548,623.55` (**+306,069.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,564.15` vs AEMO Baseline `A$52,714.36` (**-6,150.21**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,897,516.43` (`476.6 MWh`) vs AEMO Baseline `A$1,597,413.67` (`592.8 MWh`) (**+300,102.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.22 | 9.77 | -26.1% |
| QLD1 | 11.41 | 8.47 | -25.7% |
| SA1 | 31.55 | 26.12 | -17.2% |
| TAS1 | 19.21 | 13.68 | -28.8% |
| VIC1 | 24.78 | 17.83 | -28.0% |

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
