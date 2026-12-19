# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T04:35:00+11:00`
- **Published (Sydney):** `2026-12-20T04:27:13.611728+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `2d2653c5db72ee8153aafb0cb64ff7b3fb1bf96676ad5886dff131954b16b874`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0435.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 87.64 | **82.00** | 74.9 / 82.2 / 88.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.00 | **76.18** | 70.5 / 76.1 / 82.0 | +0.0 MW | +0.0 MW |
| **SA1** | 72.02 | **69.14** | 60.5 / 69.4 / 76.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 80.65 | **76.20** | 68.1 / 76.7 / 82.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 76.65 | **72.05** | 64.2 / 72.4 / 78.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2972` (`v3`: 825 · `v4`: 1516 · `v5`: 631)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,298,394.17` vs AEMO Baseline `A$1,055,162.12` (**+243,232.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,277,062.61` vs AEMO Baseline `A$1,033,730.39` (**+243,332.22**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,165.91` vs AEMO Baseline `A$38,292.67` (**-5,126.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,288,092.08` (`224.0 MWh`) vs AEMO Baseline `A$1,077,941.54` (`573.5 MWh`) (**+210,150.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.51 | 10.97 | -29.2% |
| QLD1 | 13.40 | 9.90 | -26.1% |
| SA1 | 37.28 | 31.44 | -15.7% |
| TAS1 | 14.71 | 11.69 | -20.5% |
| VIC1 | 15.21 | 12.39 | -18.6% |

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
