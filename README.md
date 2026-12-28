# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T20:15:00+11:00`
- **Published (Sydney):** `2026-12-28T20:07:11.798897+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `25e7bab2d85399ae292e190c072f05f0cfea89a84feb8d22e87ae4d2b31c8055`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-2015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 158.84 | **148.14** | 133.9 / 148.3 / 162.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 174.50 | **187.03** | 157.2 / 183.6 / 226.5 | +0.0 MW | +0.0 MW |
| **SA1** | 150.16 | **162.78** | 144.7 / 160.6 / 188.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 110.22 | **114.23** | 104.7 / 113.6 / 125.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 147.92 | **152.72** | 137.5 / 151.6 / 171.5 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5339` (`v3`: 825 · `v4`: 1516 · `v5`: 2998)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,114,675.33` vs AEMO Baseline `A$1,744,390.00` (**+370,285.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,075,611.53` vs AEMO Baseline `A$1,707,633.69` (**+367,977.84**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,988.75` vs AEMO Baseline `A$59,130.50` (**-7,141.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,146,721.33` (`598.4 MWh`) vs AEMO Baseline `A$1,781,121.12` (`615.2 MWh`) (**+365,600.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.35 | 9.38 | -24.0% |
| QLD1 | 10.51 | 7.92 | -24.7% |
| SA1 | 28.18 | 22.73 | -19.3% |
| TAS1 | 18.64 | 12.98 | -30.3% |
| VIC1 | 22.15 | 15.95 | -28.0% |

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
