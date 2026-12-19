# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T08:50:00+11:00`
- **Published (Sydney):** `2026-12-20T08:42:33.053998+11:00` (**`+147s`** before interval start)
- **SHA-256 Digest:** `8ee9dbf7c0654e441423b00b68773000d62713aa5b63e4d1382780d85886b5c6`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0850.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 46.84 | **48.44** | 40.8 / 48.0 / 57.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 40.10 | **37.95** | 30.8 / 37.9 / 45.4 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-12.47** | -27.5 / -10.7 / -3.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-5.21** | -15.3 / -5.4 / 5.6 | +0.0 MW | -100.0 MW |
| **VIC1** | -44.35 | **-1.59** | -26.7 / -0.5 / 19.3 | +0.0 MW | -100.0 MW |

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
