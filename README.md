# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T16:00:00+11:00`
- **Published (Sydney):** `2026-12-27T15:52:16.031154+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `1ec636185e6928fcf300b6db9867edd163823de94e33743f73581706307e67ca`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-1600.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.58 | **54.43** | 41.5 / 53.6 / 70.6 | +0.0 MW | -100.0 MW |
| **QLD1** | 39.54 | **40.71** | 31.9 / 39.9 / 52.6 | -100.0 MW | +0.0 MW |
| **SA1** | -20.65 | **-20.16** | -32.4 / -19.7 / -9.5 | -100.0 MW | -100.0 MW |
| **TAS1** | 0.01 | **7.56** | -2.4 / 5.4 / 25.2 | +0.0 MW | -100.0 MW |
| **VIC1** | 0.01 | **5.62** | -4.1 / 4.6 / 18.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5014` (`v3`: 825 · `v4`: 1516 · `v5`: 2673)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,021,289.13` vs AEMO Baseline `A$1,675,622.31` (**+345,666.82**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,984,594.61` vs AEMO Baseline `A$1,640,844.46` (**+343,750.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,807.54` vs AEMO Baseline `A$56,250.62` (**-6,443.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,040,899.99` (`763.1 MWh`) vs AEMO Baseline `A$1,700,586.94` (`563.6 MWh`) (**+340,313.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.51 | 9.41 | -24.8% |
| QLD1 | 10.59 | 7.92 | -25.1% |
| SA1 | 28.26 | 23.43 | -17.1% |
| TAS1 | 19.18 | 13.25 | -30.9% |
| VIC1 | 22.85 | 16.44 | -28.1% |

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
