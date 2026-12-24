# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T05:35:00+11:00`
- **Published (Sydney):** `2026-12-25T05:27:28.514262+11:00` (**`+152s`** before interval start)
- **SHA-256 Digest:** `12f43e35eecb0b9e1015c784e6f5a9c3565cb23b728fc500976cba3ee9b4f975`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0535.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 58.95 | **59.56** | 51.9 / 59.2 / 68.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 55.53 | **60.37** | 52.4 / 60.1 / 69.1 | +0.0 MW | +0.0 MW |
| **SA1** | 28.39 | **27.16** | 20.5 / 27.2 / 33.7 | +100.0 MW | +100.0 MW |
| **TAS1** | 15.93 | **13.79** | 7.4 / 13.9 / 19.8 | +0.0 MW | +100.0 MW |
| **VIC1** | 15.00 | **14.72** | 8.6 / 14.4 / 21.7 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4363` (`v3`: 825 · `v4`: 1516 · `v5`: 2022)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,886,881.02` vs AEMO Baseline `A$1,579,611.98` (**+307,269.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,854,692.95` vs AEMO Baseline `A$1,548,496.29` (**+306,196.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,579.03` vs AEMO Baseline `A$52,729.89` (**-6,150.85**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,897,886.74` (`476.6 MWh`) vs AEMO Baseline `A$1,598,696.33` (`591.4 MWh`) (**+299,190.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.21 | 9.76 | -26.1% |
| QLD1 | 11.41 | 8.47 | -25.7% |
| SA1 | 31.52 | 26.10 | -17.2% |
| TAS1 | 19.21 | 13.67 | -28.8% |
| VIC1 | 24.77 | 17.82 | -28.0% |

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
