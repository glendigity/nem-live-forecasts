# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T00:00:00+11:00`
- **Published (Sydney):** `2026-12-18T23:52:09.660278+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `0df6a52fb501e2e1a83a7cf17365d695d0df7fcad6eca7e8edcc0e5fe6d690a5`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **107.00** | 95.6 / 107.8 / 116.4 | +100.0 MW | +100.0 MW |
| **QLD1** | 102.74 | **99.67** | 91.5 / 99.9 / 107.0 | +0.0 MW | +100.0 MW |
| **SA1** | 81.62 | **80.41** | 61.9 / 80.7 / 98.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 68.96 | **68.04** | 57.8 / 68.2 / 77.6 | +100.0 MW | +0.0 MW |
| **VIC1** | 40.00 | **53.14** | 35.3 / 49.8 / 80.2 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2637` (`v3`: 825 · `v4`: 1516 · `v5`: 296)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,222,873.79` vs AEMO Baseline `A$985,015.87` (**+237,857.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,203,533.98` vs AEMO Baseline `A$965,515.37` (**+238,018.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,359.16` vs AEMO Baseline `A$36,271.17` (**-4,912.01**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,214,870.48` (`327.0 MWh`) vs AEMO Baseline `A$996,060.44` (`501.2 MWh`) (**+218,810.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.35 | 11.40 | -30.2% |
| QLD1 | 14.45 | 10.53 | -27.1% |
| SA1 | 40.79 | 34.36 | -15.8% |
| TAS1 | 15.42 | 12.03 | -22.0% |
| VIC1 | 15.44 | 12.50 | -19.0% |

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
