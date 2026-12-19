# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T08:55:00+11:00`
- **Published (Sydney):** `2026-12-20T08:47:12.584347+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `5cae10f5cc1b752f4df9dad6fe20d3bd391b2d9c9ab2a031422aea2803251dc9`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0855.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 25.43 | **29.56** | 21.0 / 28.3 / 42.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 23.35 | **23.09** | 14.4 / 22.5 / 33.7 | -100.0 MW | +0.0 MW |
| **SA1** | -7.01 | **-11.23** | -22.1 / -10.2 / -4.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -8.22 | **-6.44** | -14.8 / -6.8 / 3.3 | +0.0 MW | -100.0 MW |
| **VIC1** | -8.00 | **-10.31** | -16.3 / -10.1 / -5.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3015` (`v3`: 825 · `v4`: 1516 · `v5`: 674)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,305,005.42` vs AEMO Baseline `A$1,073,970.03` (**+231,035.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,283,251.56` vs AEMO Baseline `A$1,052,088.30` (**+231,163.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,449.34` vs AEMO Baseline `A$38,607.72` (**-5,158.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,316,631.08` (`217.4 MWh`) vs AEMO Baseline `A$1,090,071.99` (`269.4 MWh`) (**+226,559.09**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.43 | 10.93 | -29.1% |
| QLD1 | 13.31 | 9.85 | -26.0% |
| SA1 | 36.85 | 31.08 | -15.6% |
| TAS1 | 14.61 | 11.61 | -20.5% |
| VIC1 | 15.12 | 12.29 | -18.7% |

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
