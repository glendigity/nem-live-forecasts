# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T16:00:00+11:00`
- **Published (Sydney):** `2026-12-20T15:52:20.205219+11:00` (**`+160s`** before interval start)
- **SHA-256 Digest:** `5a9095b55753e4545ee2effaf4aa65b1d4e8d9cc369c9617e75d65d1c322b492`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1600.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 61.02 | **59.26** | 50.1 / 59.5 / 67.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 55.67 | **54.41** | 46.0 / 54.4 / 63.0 | -100.0 MW | +0.0 MW |
| **SA1** | 30.01 | **16.89** | -11.1 / 17.6 / 43.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -77.79 | **-15.11** | -63.4 / -11.4 / 22.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -303.84 | **-11.43** | -102.0 / -9.7 / 55.0 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3095` (`v3`: 825 · `v4`: 1516 · `v5`: 754)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,316,700.05` vs AEMO Baseline `A$1,087,117.69` (**+229,582.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,294,547.44` vs AEMO Baseline `A$1,064,787.17` (**+229,760.27**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,918.98` vs AEMO Baseline `A$39,076.52` (**-5,157.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,332,515.03` (`520.6 MWh`) vs AEMO Baseline `A$1,099,947.73` (`499.2 MWh`) (**+232,567.30**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.18 | 10.82 | -28.7% |
| QLD1 | 13.12 | 9.71 | -26.0% |
| SA1 | 35.98 | 30.39 | -15.5% |
| TAS1 | 15.15 | 11.83 | -22.0% |
| VIC1 | 15.83 | 12.55 | -20.7% |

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
