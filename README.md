# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T19:35:00+11:00`
- **Published (Sydney):** `2026-12-20T19:27:16.475076+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `93965c94a43a2c97db117ee93cc24375eddb694cdbe8423fd6d62d9a0c4d29d8`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1935.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.78 | **89.35** | 81.4 / 89.6 / 96.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 83.24 | **85.05** | 78.5 / 85.0 / 91.8 | +0.0 MW | +0.0 MW |
| **SA1** | 93.49 | **114.20** | 94.7 / 112.4 / 139.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.87 | **93.50** | 83.3 / 93.1 / 105.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 90.98 | **99.25** | 87.0 / 98.7 / 113.2 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3137` (`v3`: 825 · `v4`: 1516 · `v5`: 796)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,316,811.22` vs AEMO Baseline `A$1,083,455.37` (**+233,355.85**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,294,130.86` vs AEMO Baseline `A$1,060,562.82` (**+233,568.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$35,240.57` vs AEMO Baseline `A$40,319.10` (**-5,078.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,365,160.09` (`890.1 MWh`) vs AEMO Baseline `A$1,126,968.66` (`783.3 MWh`) (**+238,191.43**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.14 | 10.84 | -28.4% |
| QLD1 | 13.08 | 9.72 | -25.7% |
| SA1 | 35.82 | 30.18 | -15.7% |
| TAS1 | 15.29 | 11.88 | -22.3% |
| VIC1 | 16.32 | 12.54 | -23.2% |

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
