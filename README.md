# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T05:45:00+11:00`
- **Published (Sydney):** `2026-12-30T05:37:09.107566+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `eb5525c53cfb5c6c7fde0bdff4271e4d809c954f6fce675454038485a782e7b6`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0545.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.00 | **103.98** | 96.4 / 103.9 / 111.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 102.43 | **107.14** | 99.0 / 106.6 / 116.8 | +0.0 MW | +0.0 MW |
| **SA1** | 47.04 | **47.20** | 37.6 / 46.9 / 57.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.10 | **50.66** | 28.3 / 52.6 / 67.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **14.86** | 8.1 / 14.3 / 23.4 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5719` (`v3`: 825 · `v4`: 1516 · `v5`: 3378)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,338,187.16` vs AEMO Baseline `A$1,944,348.62` (**+393,838.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,295,473.74` vs AEMO Baseline `A$1,904,239.14` (**+391,234.59**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,313.91` vs AEMO Baseline `A$64,861.26` (**-8,547.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,327,728.71` (`245.9 MWh`) vs AEMO Baseline `A$1,946,745.27` (`274.4 MWh`) (**+380,983.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.13 | 9.26 | -23.7% |
| QLD1 | 10.79 | 8.09 | -25.0% |
| SA1 | 27.41 | 22.14 | -19.2% |
| TAS1 | 19.97 | 13.76 | -31.1% |
| VIC1 | 23.89 | 17.16 | -28.2% |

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
