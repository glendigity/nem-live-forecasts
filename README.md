# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T08:15:00+11:00`
- **Published (Sydney):** `2026-12-25T08:07:15.348606+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `3a3fa71c08e47a11644eeafe3fed4a4c3d500c34f90552fe3d824971cac53a34`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0815.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.40 | **20.65** | 15.4 / 20.6 / 26.0 | +0.0 MW | +0.0 MW |
| **QLD1** | -3.00 | **-5.08** | -8.8 / -4.9 / -1.9 | +0.0 MW | +0.0 MW |
| **SA1** | -7.01 | **-9.87** | -19.4 / -8.8 / -4.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -69.18 | **-27.51** | -47.6 / -27.1 / -9.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -64.55 | **-14.91** | -44.0 / -12.6 / 6.0 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4399` (`v3`: 825 · `v4`: 1516 · `v5`: 2058)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,892,129.64` vs AEMO Baseline `A$1,584,054.61` (**+308,075.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,859,633.24` vs AEMO Baseline `A$1,552,430.60` (**+307,202.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,730.41` vs AEMO Baseline `A$52,854.88` (**-6,124.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,906,337.46` (`309.4 MWh`) vs AEMO Baseline `A$1,605,257.29` (`307.6 MWh`) (**+301,080.17**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.19 | 9.77 | -26.0% |
| QLD1 | 11.39 | 8.46 | -25.7% |
| SA1 | 31.30 | 25.92 | -17.2% |
| TAS1 | 19.15 | 13.64 | -28.8% |
| VIC1 | 24.69 | 17.75 | -28.1% |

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
