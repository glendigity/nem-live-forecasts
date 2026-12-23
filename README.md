# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T18:05:00+11:00`
- **Published (Sydney):** `2026-12-23T17:57:31.552964+11:00` (**`+149s`** before interval start)
- **SHA-256 Digest:** `ecc04303d14b70a988f7af4352482a7c2525cc138c32862ee73c1579f307881b`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1805.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.48 | **80.87** | 72.6 / 80.8 / 89.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 85.07 | **91.83** | 82.0 / 90.8 / 104.9 | +0.0 MW | +0.0 MW |
| **SA1** | -64.25 | **-45.95** | -67.4 / -46.5 / -22.6 | -100.0 MW | -100.0 MW |
| **TAS1** | 73.14 | **-13.11** | -46.2 / -16.8 / 37.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -20.00 | **-7.15** | -19.2 / -7.6 / 6.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3952` (`v3`: 825 · `v4`: 1516 · `v5`: 1611)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,827,121.36` vs AEMO Baseline `A$1,534,707.06` (**+292,414.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,797,081.63` vs AEMO Baseline `A$1,504,926.59` (**+292,155.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,735.12` vs AEMO Baseline `A$50,827.14` (**-6,092.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,851,162.53` (`659.0 MWh`) vs AEMO Baseline `A$1,561,233.69` (`596.1 MWh`) (**+289,928.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.76 | 10.08 | -26.7% |
| QLD1 | 11.82 | 8.79 | -25.6% |
| SA1 | 33.93 | 27.98 | -17.5% |
| TAS1 | 17.93 | 13.85 | -22.8% |
| VIC1 | 26.48 | 18.94 | -28.5% |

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
