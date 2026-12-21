# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T11:25:00+11:00`
- **Published (Sydney):** `2026-12-21T11:17:14.540872+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `7f4d0f76472ad61000e7e7e7d5fabf4d5a6ec8a01a8220f37671ab4dfbef1ec9`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 51.00 | **46.13** | 32.2 / 47.1 / 57.2 | +0.0 MW | +0.0 MW |
| **QLD1** | -3.56 | **8.85** | -0.5 / 6.5 / 25.1 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **3.95** | -5.2 / 2.4 / 18.0 | -100.0 MW | +0.0 MW |
| **TAS1** | 0.01 | **13.84** | 1.8 / 11.3 / 34.0 | +0.0 MW | -100.0 MW |
| **VIC1** | 0.00 | **9.31** | -0.1 / 8.2 / 21.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3324` (`v3`: 825 · `v4`: 1516 · `v5`: 983)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,385,813.17` vs AEMO Baseline `A$1,132,425.62` (**+253,387.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,362,055.08` vs AEMO Baseline `A$1,108,834.51` (**+253,220.57**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,110.00` vs AEMO Baseline `A$42,920.29` (**-5,810.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,398,343.02` (`256.3 MWh`) vs AEMO Baseline `A$1,150,899.00` (`176.1 MWh`) (**+247,444.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.76 | 10.58 | -28.3% |
| QLD1 | 12.66 | 9.40 | -25.7% |
| SA1 | 34.39 | 28.92 | -15.9% |
| TAS1 | 14.84 | 11.58 | -22.0% |
| VIC1 | 15.75 | 12.12 | -23.1% |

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
