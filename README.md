# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T00:10:00+11:00`
- **Published (Sydney):** `2026-12-18T00:02:11.301570+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `4eb5f4ac6251ec0b4f6c7b1c5c17f526d1783c76d2d002d2f2ba9d659bc7d90f`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0010.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.67 | **127.99** | 117.5 / 128.5 / 137.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 119.38 | **119.49** | 111.1 / 119.5 / 127.8 | +0.0 MW | +0.0 MW |
| **SA1** | 95.43 | **93.67** | 81.9 / 94.4 / 102.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 62.92 | **61.76** | 53.0 / 61.9 / 69.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **23.56** | 8.9 / 21.3 / 44.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2357` (`v3`: 825 · `v4`: 1516 · `v5`: 16)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,167,144.33` vs AEMO Baseline `A$929,249.97` (**+237,894.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,149,682.63` vs AEMO Baseline `A$911,471.39` (**+238,211.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,197.41` vs AEMO Baseline `A$33,992.15` (**-4,794.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,154,750.35` (`277.3 MWh`) vs AEMO Baseline `A$945,980.03` (`512.3 MWh`) (**+208,770.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.67 | 11.42 | -31.5% |
| QLD1 | 14.67 | 10.70 | -27.1% |
| SA1 | 44.47 | 37.46 | -15.8% |
| TAS1 | 15.80 | 12.18 | -22.9% |
| VIC1 | 16.05 | 12.87 | -19.8% |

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
