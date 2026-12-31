# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T15:25:00+11:00`
- **Published (Sydney):** `2026-12-31T15:17:06.402346+11:00` (**`+174s`** before interval start)
- **SHA-256 Digest:** `050c1f41a7b4352d50db7a24281df795c89406d0d7f344396e809e7c86e26d7a`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1525.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.20 | **75.80** | 63.3 / 74.8 / 91.4 | +0.0 MW | -100.0 MW |
| **QLD1** | 57.41 | **68.85** | 56.7 / 67.1 / 86.6 | +0.0 MW | +0.0 MW |
| **SA1** | -176.00 | **-122.19** | -229.8 / -110.4 / -43.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-10.37** | -19.8 / -10.0 / -2.3 | -100.0 MW | +0.0 MW |
| **VIC1** | -12.11 | **-14.14** | -23.5 / -13.8 / -5.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6098` (`v3`: 825 · `v4`: 1516 · `v5`: 3757)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,436,986.77` vs AEMO Baseline `A$2,037,169.22` (**+399,817.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,391,412.42` vs AEMO Baseline `A$1,994,363.25` (**+397,049.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,276.77` vs AEMO Baseline `A$70,094.78` (**-8,818.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,459,638.35` (`726.3 MWh`) vs AEMO Baseline `A$2,064,198.67` (`765.8 MWh`) (**+395,439.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.96 | 9.22 | -22.9% |
| QLD1 | 10.98 | 8.16 | -25.7% |
| SA1 | 26.67 | 21.67 | -18.8% |
| TAS1 | 19.73 | 13.66 | -30.8% |
| VIC1 | 22.93 | 16.48 | -28.2% |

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
