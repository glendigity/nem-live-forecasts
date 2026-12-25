# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T18:35:00+11:00`
- **Published (Sydney):** `2026-12-25T18:28:24.087531+11:00` (**`+96s`** before interval start)
- **SHA-256 Digest:** `7d27bf11bfbaa799bd63575af1ca7a9ff130df6cfb064225b3b87c941cab4fe1`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1835.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 0.00 | **61.78** | 23.9 / 66.1 / 86.9 | +0.0 MW | -100.0 MW |
| **QLD1** | 0.00 | **67.06** | 30.0 / 70.7 / 92.4 | +0.0 MW | -100.0 MW |
| **SA1** | -10.74 | **-10.86** | -16.9 / -10.6 / -5.8 | -100.0 MW | -100.0 MW |
| **TAS1** | -7.67 | **-25.98** | -42.5 / -25.6 / -10.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -20.00 | **-30.46** | -41.2 / -29.5 / -22.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4513` (`v3`: 825 · `v4`: 1516 · `v5`: 2172)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,938.38` vs AEMO Baseline `A$1,595,612.16` (**+310,326.22**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,926.29` vs AEMO Baseline `A$1,563,620.00` (**+309,306.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,678.22` vs AEMO Baseline `A$53,804.48` (**-6,126.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,922,094.29` (`784.8 MWh`) vs AEMO Baseline `A$1,618,283.38` (`647.0 MWh`) (**+303,810.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.15 | 9.84 | -25.1% |
| QLD1 | 11.13 | 8.32 | -25.3% |
| SA1 | 30.68 | 25.47 | -17.0% |
| TAS1 | 19.40 | 13.76 | -29.1% |
| VIC1 | 24.77 | 17.73 | -28.4% |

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
