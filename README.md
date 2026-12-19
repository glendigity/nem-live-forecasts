# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T15:20:00+11:00`
- **Published (Sydney):** `2026-12-19T15:12:12.388948+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `d379b097280cb8624db0a4e87ba1ec83b0a41aeea52cca36989e1adbfdb57d84`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1520.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.98 | **76.93** | 63.5 / 75.5 / 94.8 | +0.0 MW | -100.0 MW |
| **QLD1** | 54.04 | **62.91** | 51.2 / 61.6 / 78.5 | +0.0 MW | -100.0 MW |
| **SA1** | -48.03 | **-38.27** | -62.2 / -39.0 / -11.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -17.55 | **-22.40** | -31.1 / -21.7 / -16.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-20.14** | -26.8 / -19.6 / -15.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2813` (`v3`: 825 · `v4`: 1516 · `v5`: 472)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,266,165.97` vs AEMO Baseline `A$1,043,462.41` (**+222,703.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,245,946.91` vs AEMO Baseline `A$1,022,935.35` (**+223,011.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,422.00` vs AEMO Baseline `A$37,331.35` (**-4,909.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,268,567.98` (`360.4 MWh`) vs AEMO Baseline `A$1,050,182.98` (`374.9 MWh`) (**+218,385.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.96 | 11.21 | -29.8% |
| QLD1 | 13.86 | 10.17 | -26.7% |
| SA1 | 39.01 | 32.91 | -15.7% |
| TAS1 | 15.03 | 11.96 | -20.5% |
| VIC1 | 15.39 | 12.61 | -18.1% |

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
