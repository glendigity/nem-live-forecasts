# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T01:40:00+11:00`
- **Published (Sydney):** `2026-12-24T01:32:12.280883+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `bea61c76b29ef8029e1ad77c3e17b7f6e9c097d4a6561f6126cf99b9953cde2c`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-0140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 85.95 | **83.77** | 74.2 / 83.7 / 94.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 88.00 | **91.21** | 81.4 / 90.9 / 102.0 | +0.0 MW | +0.0 MW |
| **SA1** | 27.28 | **28.70** | 20.4 / 28.2 / 38.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 101.15 | **19.92** | -3.4 / 18.7 / 49.8 | +0.0 MW | +100.0 MW |
| **VIC1** | -8.01 | **-4.99** | -10.4 / -5.5 / 1.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4047` (`v3`: 825 · `v4`: 1516 · `v5`: 1706)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,841,590.97` vs AEMO Baseline `A$1,545,327.30` (**+296,263.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,811,221.57` vs AEMO Baseline `A$1,515,220.36` (**+296,001.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,051.10` vs AEMO Baseline `A$51,156.83` (**-6,105.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,856,731.12` (`628.5 MWh`) vs AEMO Baseline `A$1,565,618.60` (`512.5 MWh`) (**+291,112.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.59 | 9.99 | -26.5% |
| QLD1 | 11.67 | 8.69 | -25.5% |
| SA1 | 33.26 | 27.47 | -17.4% |
| TAS1 | 19.06 | 13.78 | -27.7% |
| VIC1 | 25.92 | 18.57 | -28.4% |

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
