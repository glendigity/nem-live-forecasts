# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T13:20:00+11:00`
- **Published (Sydney):** `2026-12-19T13:12:12.836148+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `1b480a8dfa660aafabf841140cccfb6725586d935f38154911ad14c66edcf285`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1320.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.99 | **80.96** | 72.2 / 80.8 / 90.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 72.50 | **72.56** | 65.0 / 72.3 / 80.9 | +0.0 MW | +0.0 MW |
| **SA1** | -49.49 | **-46.54** | -63.5 / -46.2 / -30.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -47.11 | **-43.44** | -56.3 / -44.0 / -28.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-40.36** | -49.8 / -40.5 / -30.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2792` (`v3`: 825 · `v4`: 1516 · `v5`: 451)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,258,800.54` vs AEMO Baseline `A$1,035,757.81` (**+223,042.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,238,681.75` vs AEMO Baseline `A$1,015,339.36` (**+223,342.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,158.40` vs AEMO Baseline `A$37,068.42` (**-4,910.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,260,438.35` (`268.0 MWh`) vs AEMO Baseline `A$1,041,723.24` (`274.8 MWh`) (**+218,715.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.06 | 11.26 | -29.9% |
| QLD1 | 13.95 | 10.22 | -26.7% |
| SA1 | 39.20 | 33.03 | -15.7% |
| TAS1 | 15.09 | 11.97 | -20.7% |
| VIC1 | 15.45 | 12.64 | -18.2% |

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
