# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T08:30:00+11:00`
- **Published (Sydney):** `2026-12-24T08:22:12.503728+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `0fe8a0d1238640651291da1b0b447f66eb37af1786c4e9157851a7446a4c65d6`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-0830.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 28.52 | **30.18** | 22.2 / 29.7 / 39.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 24.11 | **24.88** | 18.5 / 24.4 / 33.0 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **41.20** | -10.4 / 33.0 / 120.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -20.49 | **-16.12** | -28.9 / -18.4 / 4.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -20.00 | **-20.45** | -26.6 / -20.4 / -14.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4124` (`v3`: 825 · `v4`: 1516 · `v5`: 1783)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,858,527.62` vs AEMO Baseline `A$1,561,738.15` (**+296,789.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,827,638.99` vs AEMO Baseline `A$1,531,354.95` (**+296,284.04**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,437.17` vs AEMO Baseline `A$51,578.33` (**-6,141.16**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,861,642.98` (`322.0 MWh`) vs AEMO Baseline `A$1,570,455.97` (`246.3 MWh`) (**+291,187.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.45 | 9.88 | -26.5% |
| QLD1 | 11.55 | 8.61 | -25.4% |
| SA1 | 32.76 | 27.08 | -17.3% |
| TAS1 | 19.54 | 13.78 | -29.5% |
| VIC1 | 25.47 | 18.26 | -28.3% |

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
