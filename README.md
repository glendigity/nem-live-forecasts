# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T11:15:00+11:00`
- **Published (Sydney):** `2026-12-27T11:07:47.227832+11:00` (**`+133s`** before interval start)
- **SHA-256 Digest:** `feb5b142c1c738a4e0bceec169c59347ec8c938f0d0d4d690731cebbd98d4f90`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-1115.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -1.95 | **2.24** | -2.8 / 1.7 / 8.9 | -100.0 MW | +0.0 MW |
| **QLD1** | -6.00 | **-7.51** | -11.4 / -7.5 / -3.8 | +0.0 MW | +0.0 MW |
| **SA1** | -20.00 | **-4.67** | -17.7 / -6.7 / 14.7 | +0.0 MW | -100.0 MW |
| **TAS1** | -5.37 | **-3.15** | -7.9 / -3.8 / 3.8 | -100.0 MW | +0.0 MW |
| **VIC1** | -5.03 | **-3.15** | -8.2 / -3.5 / 2.8 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4963` (`v3`: 825 · `v4`: 1516 · `v5`: 2622)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,020,180.28` vs AEMO Baseline `A$1,676,334.16` (**+343,846.12**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,984,200.24` vs AEMO Baseline `A$1,642,056.31` (**+342,143.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,531.32` vs AEMO Baseline `A$55,962.21` (**-6,430.89**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,033,715.60` (`204.7 MWh`) vs AEMO Baseline `A$1,697,979.55` (`169.5 MWh`) (**+335,736.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.60 | 9.46 | -24.9% |
| QLD1 | 10.67 | 7.97 | -25.3% |
| SA1 | 28.49 | 23.63 | -17.1% |
| TAS1 | 19.29 | 13.27 | -31.2% |
| VIC1 | 23.05 | 16.57 | -28.1% |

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
