# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T18:00:00+11:00`
- **Published (Sydney):** `2026-12-29T17:52:17.113390+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `b1da936bc150b24bedd84d5e0f2acd32c985dccf55d9007007cb42598b6ffeab`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1800.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 98.43 | **139.57** | 110.3 / 139.1 / 170.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 173.97 | **227.95** | 174.7 / 225.4 / 290.5 | +0.0 MW | +0.0 MW |
| **SA1** | -100.00 | **-19.64** | -56.7 / -23.4 / 24.3 | +100.0 MW | -100.0 MW |
| **TAS1** | 50.10 | **72.11** | 48.2 / 64.3 / 124.0 | +100.0 MW | -100.0 MW |
| **VIC1** | -131.11 | **-66.19** | -110.6 / -71.4 / -6.9 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5585` (`v3`: 825 · `v4`: 1516 · `v5`: 3244)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,254,082.29` vs AEMO Baseline `A$1,873,763.80` (**+380,318.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,212,667.81` vs AEMO Baseline `A$1,834,799.91` (**+377,867.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$54,481.60` vs AEMO Baseline `A$62,067.47` (**-7,585.86**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,257,802.04` (`484.7 MWh`) vs AEMO Baseline `A$1,908,444.40` (`589.8 MWh`) (**+349,357.64**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.17 | 9.27 | -23.8% |
| QLD1 | 10.58 | 7.97 | -24.7% |
| SA1 | 27.78 | 22.44 | -19.2% |
| TAS1 | 19.41 | 13.49 | -30.5% |
| VIC1 | 23.28 | 16.83 | -27.7% |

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
