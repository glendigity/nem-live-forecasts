# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T14:25:00+11:00`
- **Published (Sydney):** `2027-01-01T14:18:32.132157+11:00` (**`+88s`** before interval start)
- **SHA-256 Digest:** `3e8ec44f6dad50d712d5ca988d3a256645b74f2615724aff9cc786f8e2e8977f`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1425.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -9.27 | **-5.98** | -10.6 / -6.3 / -0.4 | +0.0 MW | +0.0 MW |
| **QLD1** | -10.32 | **-8.41** | -12.5 / -8.8 / -3.1 | +0.0 MW | +0.0 MW |
| **SA1** | -41.80 | **-55.40** | -93.8 / -50.1 / -32.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -36.55 | **-35.69** | -45.0 / -36.0 / -25.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -34.42 | **-34.91** | -43.4 / -34.6 / -27.5 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6345` (`v3`: 825 · `v4`: 1516 · `v5`: 4004)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,534,980.41` vs AEMO Baseline `A$2,093,923.50` (**+441,056.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,487,562.82` vs AEMO Baseline `A$2,049,731.44` (**+437,831.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,255.99` vs AEMO Baseline `A$72,135.49` (**-8,879.51**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,550,819.62` (`570.0 MWh`) vs AEMO Baseline `A$2,121,868.90` (`572.2 MWh`) (**+428,950.72**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.78 | 9.11 | -22.7% |
| QLD1 | 10.80 | 8.04 | -25.6% |
| SA1 | 26.55 | 21.47 | -19.1% |
| TAS1 | 19.31 | 13.49 | -30.1% |
| VIC1 | 22.35 | 16.06 | -28.1% |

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
