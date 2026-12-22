# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T05:45:00+11:00`
- **Published (Sydney):** `2026-12-23T05:37:11.700186+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `ee759ca37af29715af1e164bd08f52d8337f56fe01b6b08be4b57c69155eec28`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0545.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.55 | **91.74** | 84.5 / 91.6 / 99.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 90.78 | **93.51** | 86.4 / 93.2 / 101.5 | +0.0 MW | +0.0 MW |
| **SA1** | 72.54 | **69.07** | 59.0 / 69.7 / 77.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 85.81 | **81.73** | 73.4 / 82.2 / 88.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 79.72 | **76.94** | 67.2 / 77.0 / 86.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3814` (`v3`: 825 · `v4`: 1516 · `v5`: 1473)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,672.13` vs AEMO Baseline `A$1,540,832.60` (**+293,839.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,805,829.75` vs AEMO Baseline `A$1,512,052.81` (**+293,776.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,990.53` vs AEMO Baseline `A$50,067.02` (**-6,076.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,809,304.86` (`20.4 MWh`) vs AEMO Baseline `A$1,526,581.88` (`75.7 MWh`) (**+282,722.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.84 | 10.05 | -27.4% |
| QLD1 | 11.88 | 8.82 | -25.8% |
| SA1 | 34.97 | 28.81 | -17.6% |
| TAS1 | 17.77 | 13.93 | -21.6% |
| VIC1 | 27.17 | 19.35 | -28.8% |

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
