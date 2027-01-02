# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-03T02:25:00+11:00`
- **Published (Sydney):** `2027-01-03T02:17:08.317641+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `d96a9cb32553fea3708a5612097956d9b84370a76b3017561a86f9e378bf1ded`
- **DigiCert Timestamp Proof:** `receipts/20270103/seal-20270103-0225.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 101.89 | **93.68** | 86.0 / 94.2 / 99.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.00 | **74.81** | 68.6 / 74.9 / 80.5 | +0.0 MW | +0.0 MW |
| **SA1** | 105.00 | **97.66** | 86.9 / 97.9 / 107.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 95.50 | **88.50** | 79.9 / 89.1 / 94.9 | +100.0 MW | +0.0 MW |
| **VIC1** | 103.70 | **95.85** | 86.5 / 96.2 / 104.0 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-03 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6735` (`v3`: 825 · `v4`: 1516 · `v5`: 4394)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,650,714.03` vs AEMO Baseline `A$2,150,382.04` (**+500,331.98**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,600,756.36` vs AEMO Baseline `A$2,104,351.70` (**+496,404.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,962.01` vs AEMO Baseline `A$75,191.97` (**-9,229.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,681,993.28` (`657.6 MWh`) vs AEMO Baseline `A$2,207,639.66` (`824.0 MWh`) (**+474,353.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.46 | 8.88 | -22.5% |
| QLD1 | 10.48 | 7.82 | -25.4% |
| SA1 | 25.98 | 21.26 | -18.2% |
| TAS1 | 18.83 | 13.17 | -30.0% |
| VIC1 | 21.72 | 15.47 | -28.8% |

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
