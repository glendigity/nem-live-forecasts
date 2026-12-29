# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T10:30:00+11:00`
- **Published (Sydney):** `2026-12-30T10:23:15.777067+11:00` (**`+105s`** before interval start)
- **SHA-256 Digest:** `7aa3496f827fb5b428400574f9990b97b73dcc8e00da10e5c5208789cb22306e`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.50 | **105.17** | 92.7 / 104.0 / 121.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 80.91 | **86.05** | 76.8 / 85.1 / 98.5 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-6.98** | -12.9 / -6.8 / -1.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-8.40** | -13.4 / -8.5 / -3.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-15.60** | -21.5 / -15.9 / -8.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5771` (`v3`: 825 · `v4`: 1516 · `v5`: 3430)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,335,609.64` vs AEMO Baseline `A$1,943,876.18` (**+391,733.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,685.32` vs AEMO Baseline `A$1,903,636.06` (**+389,049.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,587.29` vs AEMO Baseline `A$65,215.81` (**-8,628.51**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,337,006.03` (`276.8 MWh`) vs AEMO Baseline `A$1,953,635.56` (`233.0 MWh`) (**+383,370.46**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.08 | 9.24 | -23.5% |
| QLD1 | 10.74 | 8.06 | -25.0% |
| SA1 | 27.55 | 22.27 | -19.2% |
| TAS1 | 20.07 | 13.76 | -31.4% |
| VIC1 | 23.71 | 17.03 | -28.2% |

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
