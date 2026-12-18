# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T00:05:00+11:00`
- **Published (Sydney):** `2026-12-18T23:57:42.506707+11:00` (**`+138s`** before interval start)
- **SHA-256 Digest:** `38d00618d12cc0c12fd66c95e6b1d4f9b3b87080a3447c0ca5e02d7d783b8b07`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0005.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 119.29 | **104.67** | 92.8 / 105.7 / 114.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 101.49 | **97.30** | 89.0 / 97.7 / 104.3 | +0.0 MW | +0.0 MW |
| **SA1** | 81.22 | **78.28** | 62.1 / 78.8 / 92.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 69.03 | **67.32** | 56.3 / 67.7 / 76.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 40.00 | **49.99** | 34.3 / 47.4 / 72.7 | +100.0 MW | +0.0 MW |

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
