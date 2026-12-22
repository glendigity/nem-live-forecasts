# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T22:10:00+11:00`
- **Published (Sydney):** `2026-12-22T22:02:14.733031+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `ba8fd06ac78003f1958265fcc38ac800b58dbf3845494ba35440a2ee1d7b5939`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-2210.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **106.77** | 96.9 / 106.3 / 118.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 94.88 | **102.55** | 94.1 / 101.8 / 113.0 | +0.0 MW | +0.0 MW |
| **SA1** | 84.08 | **-0.50** | -47.3 / -2.7 / 62.8 | -100.0 MW | +0.0 MW |
| **TAS1** | 81.74 | **91.42** | 77.5 / 89.8 / 110.2 | +100.0 MW | +0.0 MW |
| **VIC1** | 87.38 | **95.99** | 80.6 / 95.0 / 113.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3726` (`v3`: 825 · `v4`: 1516 · `v5`: 1385)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,800,996.34` vs AEMO Baseline `A$1,499,735.87` (**+301,260.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,772,540.44` vs AEMO Baseline `A$1,471,513.39` (**+301,027.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,783.20` vs AEMO Baseline `A$48,800.17` (**-6,016.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,794,799.85` (`356.0 MWh`) vs AEMO Baseline `A$1,516,424.86` (`496.3 MWh`) (**+278,374.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.03 | 10.17 | -27.5% |
| QLD1 | 12.01 | 8.91 | -25.8% |
| SA1 | 35.54 | 29.25 | -17.7% |
| TAS1 | 18.06 | 14.10 | -21.9% |
| VIC1 | 27.68 | 19.66 | -29.0% |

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
