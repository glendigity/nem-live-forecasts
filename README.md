# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T03:05:00+11:00`
- **Published (Sydney):** `2026-12-27T02:57:14.311410+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `9db87caa700cd807a4eb32ee2fdb01b8da434f98ab84dac0a584bfac822fcb1a`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-0305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.40 | **99.07** | 91.1 / 99.3 / 106.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 86.31 | **88.58** | 82.2 / 88.4 / 95.4 | +0.0 MW | +0.0 MW |
| **SA1** | 102.02 | **106.31** | 95.2 / 105.4 / 120.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 92.75 | **90.34** | 83.4 / 90.6 / 96.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 97.95 | **97.82** | 89.6 / 97.6 / 106.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4866` (`v3`: 825 · `v4`: 1516 · `v5`: 2525)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,958,427.82` vs AEMO Baseline `A$1,622,914.79` (**+335,513.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,923,395.30` vs AEMO Baseline `A$1,589,366.75` (**+334,028.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,265.20` vs AEMO Baseline `A$55,481.41` (**-6,216.21**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,995,788.39` (`714.1 MWh`) vs AEMO Baseline `A$1,674,923.71` (`793.9 MWh`) (**+320,864.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.71 | 9.53 | -25.0% |
| QLD1 | 10.76 | 8.04 | -25.2% |
| SA1 | 28.87 | 23.97 | -17.0% |
| TAS1 | 19.53 | 13.41 | -31.3% |
| VIC1 | 23.35 | 16.77 | -28.2% |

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
