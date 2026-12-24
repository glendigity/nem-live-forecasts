# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T07:20:00+11:00`
- **Published (Sydney):** `2026-12-25T07:12:27.697784+11:00` (**`+153s`** before interval start)
- **SHA-256 Digest:** `d8ec66d7a6215dfcf41767e65da236d99974593c978860577e51b9633caa0e0e`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0720.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 28.88 | **39.28** | 26.2 / 37.8 / 57.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 24.11 | **30.27** | 19.3 / 29.9 / 42.9 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-11.91** | -22.0 / -10.9 / -5.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -17.39 | **-19.67** | -30.2 / -19.4 / -10.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -17.14 | **-15.17** | -27.6 / -14.9 / -3.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4387` (`v3`: 825 · `v4`: 1516 · `v5`: 2046)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,890,591.39` vs AEMO Baseline `A$1,582,481.53` (**+308,109.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,858,153.32` vs AEMO Baseline `A$1,550,899.18` (**+307,254.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,671.06` vs AEMO Baseline `A$52,795.43` (**-6,124.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,901,496.73` (`255.6 MWh`) vs AEMO Baseline `A$1,601,269.64` (`269.2 MWh`) (**+300,227.10**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.20 | 9.76 | -26.1% |
| QLD1 | 11.40 | 8.47 | -25.7% |
| SA1 | 31.38 | 25.98 | -17.2% |
| TAS1 | 19.13 | 13.62 | -28.8% |
| VIC1 | 24.65 | 17.74 | -28.0% |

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
