# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T06:05:00+11:00`
- **Published (Sydney):** `2026-12-31T05:57:20.205958+11:00` (**`+160s`** before interval start)
- **SHA-256 Digest:** `8f25bd8aad0650f33b3d9e5c3145a49284b94ef1d0483d493a210f8fa43c0b26`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0605.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 119.73 | **111.24** | 101.7 / 111.4 / 120.5 | +0.0 MW | +100.0 MW |
| **QLD1** | 101.22 | **100.45** | 92.4 / 100.3 / 108.9 | +0.0 MW | +0.0 MW |
| **SA1** | 112.44 | **109.38** | 97.5 / 109.5 / 120.9 | +100.0 MW | +100.0 MW |
| **TAS1** | 108.23 | **101.17** | 90.0 / 101.8 / 110.1 | +100.0 MW | +100.0 MW |
| **VIC1** | 112.55 | **107.70** | 97.8 / 107.7 / 117.5 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5994` (`v3`: 825 · `v4`: 1516 · `v5`: 3653)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,395,534.19` vs AEMO Baseline `A$1,975,932.94` (**+419,601.24**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,351,079.82` vs AEMO Baseline `A$1,934,511.85` (**+416,567.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,608.81` vs AEMO Baseline `A$69,424.27` (**-8,815.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,397,611.36` (`364.8 MWh`) vs AEMO Baseline `A$2,006,337.09` (`511.6 MWh`) (**+391,274.27**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.06 | 9.26 | -23.2% |
| QLD1 | 10.99 | 8.16 | -25.8% |
| SA1 | 26.80 | 21.66 | -19.2% |
| TAS1 | 19.80 | 13.59 | -31.4% |
| VIC1 | 23.15 | 16.63 | -28.2% |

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
