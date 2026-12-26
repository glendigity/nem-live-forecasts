# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T16:00:00+11:00`
- **Published (Sydney):** `2026-12-26T15:53:14.557346+11:00` (**`+106s`** before interval start)
- **SHA-256 Digest:** `7c5c6714f7fa003ad203758bd611244fe30602ac798d17474b8d9015ef234c09`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1600.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -7.19 | **-5.79** | -10.5 / -6.2 / 0.5 | -100.0 MW | -100.0 MW |
| **QLD1** | -6.00 | **-6.01** | -9.9 / -6.2 / -1.2 | -100.0 MW | -100.0 MW |
| **SA1** | -6.33 | **-9.70** | -18.3 / -8.7 / -4.7 | -100.0 MW | -100.0 MW |
| **TAS1** | 40.10 | **-5.44** | -24.8 / -8.1 / 22.8 | +0.0 MW | +100.0 MW |
| **VIC1** | -6.92 | **-6.96** | -11.7 / -7.0 / -2.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4742` (`v3`: 825 · `v4`: 1516 · `v5`: 2401)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,934,690.58` vs AEMO Baseline `A$1,613,584.55` (**+321,106.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,900,546.79` vs AEMO Baseline `A$1,580,721.32` (**+319,825.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,596.07` vs AEMO Baseline `A$54,779.06` (**-6,182.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,949,142.86` (`597.0 MWh`) vs AEMO Baseline `A$1,635,500.37` (`547.1 MWh`) (**+313,642.49**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.81 | 9.59 | -25.2% |
| QLD1 | 10.83 | 8.09 | -25.3% |
| SA1 | 29.40 | 24.40 | -17.0% |
| TAS1 | 19.66 | 13.53 | -31.2% |
| VIC1 | 23.76 | 17.05 | -28.3% |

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
