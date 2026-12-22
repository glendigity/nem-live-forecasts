# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T23:25:00+11:00`
- **Published (Sydney):** `2026-12-22T23:17:09.761550+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `058a8806de2fbfb22011f677ae749c20dc8e47596632c0ec3682a2bacc2ccc36`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-2325.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 124.35 | **118.38** | 106.7 / 118.3 / 130.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 107.83 | **112.44** | 102.7 / 111.9 / 123.8 | +0.0 MW | +0.0 MW |
| **SA1** | 102.65 | **99.84** | 86.1 / 100.4 / 111.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 97.89 | **96.95** | 87.0 / 97.1 / 106.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 110.64 | **108.34** | 96.5 / 108.2 / 120.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3738` (`v3`: 825 · `v4`: 1516 · `v5`: 1397)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,817,372.22` vs AEMO Baseline `A$1,518,572.60` (**+298,799.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,788,749.65` vs AEMO Baseline `A$1,490,158.45` (**+298,591.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,847.16` vs AEMO Baseline `A$48,862.47` (**-6,015.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,798,541.88` (`191.9 MWh`) vs AEMO Baseline `A$1,517,999.06` (`305.1 MWh`) (**+280,542.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.00 | 10.15 | -27.5% |
| QLD1 | 12.00 | 8.90 | -25.8% |
| SA1 | 35.52 | 29.22 | -17.7% |
| TAS1 | 18.02 | 14.08 | -21.9% |
| VIC1 | 27.62 | 19.64 | -28.9% |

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
