# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T09:05:00+11:00`
- **Published (Sydney):** `2026-12-23T08:57:23.642407+11:00` (**`+157s`** before interval start)
- **SHA-256 Digest:** `2b7c5b460f5e8db0966090190adda62266d2b8124cb77c994d5a3ae768751804`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0905.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.52 | **71.50** | 61.6 / 71.0 / 83.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 62.23 | **64.13** | 55.5 / 63.7 / 74.2 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-8.21** | -13.0 / -8.1 / -4.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 70.47 | **65.01** | 34.2 / 65.6 / 93.6 | +0.0 MW | +100.0 MW |
| **VIC1** | 66.77 | **56.84** | 24.0 / 55.9 / 92.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3849` (`v3`: 825 · `v4`: 1516 · `v5`: 1508)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,826,843.28` vs AEMO Baseline `A$1,542,534.83` (**+284,308.45**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,797,699.85` vs AEMO Baseline `A$1,513,625.46` (**+284,074.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,216.74` vs AEMO Baseline `A$50,295.69` (**-6,078.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,838,328.26` (`279.1 MWh`) vs AEMO Baseline `A$1,556,289.70` (`102.4 MWh`) (**+282,038.57**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.78 | 10.01 | -27.3% |
| QLD1 | 11.83 | 8.79 | -25.7% |
| SA1 | 34.70 | 28.61 | -17.6% |
| TAS1 | 17.68 | 13.88 | -21.5% |
| VIC1 | 26.98 | 19.23 | -28.7% |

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
