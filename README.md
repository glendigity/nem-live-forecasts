# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T19:40:00+11:00`
- **Published (Sydney):** `2026-12-26T19:32:13.651936+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `18fef6fa74afc75a93c940eda2a8c1870eea868c4deef20074221a04982dc1fb`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1940.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.40 | **96.40** | 88.5 / 97.0 / 102.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 92.50 | **94.34** | 87.5 / 94.3 / 101.3 | +0.0 MW | +0.0 MW |
| **SA1** | 67.69 | **74.81** | 61.8 / 74.1 / 90.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 45.41 | **51.60** | 42.3 / 50.6 / 64.0 | -23.5 MW | -100.0 MW |
| **VIC1** | 19.18 | **36.94** | 21.6 / 35.2 / 57.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4779` (`v3`: 825 · `v4`: 1516 · `v5`: 2438)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,940,970.49` vs AEMO Baseline `A$1,620,514.47` (**+320,456.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,906,256.61` vs AEMO Baseline `A$1,587,074.77` (**+319,181.84**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,025.91` vs AEMO Baseline `A$55,203.17` (**-6,177.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,990,314.83` (`922.0 MWh`) vs AEMO Baseline `A$1,668,462.51` (`811.1 MWh`) (**+321,852.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.84 | 9.62 | -25.1% |
| QLD1 | 10.86 | 8.12 | -25.2% |
| SA1 | 29.24 | 24.28 | -16.9% |
| TAS1 | 19.78 | 13.57 | -31.4% |
| VIC1 | 23.64 | 16.97 | -28.2% |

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
