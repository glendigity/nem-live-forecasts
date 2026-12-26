# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T14:50:00+11:00`
- **Published (Sydney):** `2026-12-26T14:42:34.474070+11:00` (**`+146s`** before interval start)
- **SHA-256 Digest:** `5ef28ae3a219b0bf109b577b2bd381fb6f811f8c75d327b2444184c11a49a7f0`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1450.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -8.72 | **-8.27** | -12.5 / -8.5 / -3.5 | +0.0 MW | +0.0 MW |
| **QLD1** | -7.01 | **-8.94** | -12.5 / -8.8 / -5.7 | +0.0 MW | +0.0 MW |
| **SA1** | -7.74 | **-9.09** | -15.3 / -8.8 / -4.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.08 | **-1.44** | -31.7 / -3.0 / 37.8 | +0.0 MW | +100.0 MW |
| **VIC1** | -8.10 | **-8.63** | -13.8 / -8.5 / -4.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4732` (`v3`: 825 · `v4`: 1516 · `v5`: 2391)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,934,045.54` vs AEMO Baseline `A$1,613,016.67` (**+321,028.87**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,899,986.56` vs AEMO Baseline `A$1,580,232.84` (**+319,753.71**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,507.64` vs AEMO Baseline `A$54,678.41` (**-6,170.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,948,494.20` (`518.9 MWh`) vs AEMO Baseline `A$1,634,911.25` (`473.9 MWh`) (**+313,582.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.84 | 9.60 | -25.2% |
| QLD1 | 10.85 | 8.10 | -25.4% |
| SA1 | 29.46 | 24.45 | -17.0% |
| TAS1 | 19.57 | 13.55 | -30.8% |
| VIC1 | 23.81 | 17.08 | -28.3% |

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
