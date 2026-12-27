# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T17:30:00+11:00`
- **Published (Sydney):** `2026-12-27T17:22:19.338202+11:00` (**`+161s`** before interval start)
- **SHA-256 Digest:** `0002cb89c43cb46f98a528f728e2f7374320d427b1c9a6b3adac97976df76f65`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-1730.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.83 | **92.03** | 80.9 / 91.7 / 104.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.00 | **96.12** | 81.0 / 94.6 / 116.4 | +0.0 MW | +0.0 MW |
| **SA1** | -15.42 | **-6.94** | -20.2 / -11.0 / 20.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 16.21 | **26.55** | 13.0 / 22.1 / 55.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **27.44** | 13.1 / 24.0 / 53.2 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5031` (`v3`: 825 · `v4`: 1516 · `v5`: 2690)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,024,387.31` vs AEMO Baseline `A$1,678,895.54` (**+345,491.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,987,401.31` vs AEMO Baseline `A$1,643,651.03` (**+343,750.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,159.73` vs AEMO Baseline `A$56,622.22` (**-6,462.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,056,302.82` (`965.0 MWh`) vs AEMO Baseline `A$1,714,888.83` (`893.5 MWh`) (**+341,413.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.58 | 9.49 | -24.5% |
| QLD1 | 10.65 | 8.00 | -24.9% |
| SA1 | 28.20 | 23.38 | -17.1% |
| TAS1 | 19.16 | 13.28 | -30.7% |
| VIC1 | 22.81 | 16.42 | -28.0% |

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
