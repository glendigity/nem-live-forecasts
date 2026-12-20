# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T10:35:00+11:00`
- **Published (Sydney):** `2026-12-21T10:27:24.392944+11:00` (**`+156s`** before interval start)
- **SHA-256 Digest:** `fdf9cec4c80ddcbf90e2ec6fde6f6f105a27bcae948a07bf25fa97c72f5a0a2e`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1035.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 51.00 | **48.92** | 36.4 / 49.6 / 59.5 | +0.0 MW | +0.0 MW |
| **QLD1** | -3.81 | **9.24** | 0.4 / 6.9 / 25.4 | +0.0 MW | +0.0 MW |
| **SA1** | 2.72 | **1.70** | -12.5 / 2.2 / 14.0 | +0.0 MW | -100.0 MW |
| **TAS1** | -5.82 | **9.06** | -4.4 / 6.7 / 30.4 | +0.0 MW | -100.0 MW |
| **VIC1** | -8.01 | **4.61** | -6.4 / 3.2 / 19.9 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3312` (`v3`: 825 · `v4`: 1516 · `v5`: 971)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,385,965.72` vs AEMO Baseline `A$1,132,177.31` (**+253,788.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,362,298.04` vs AEMO Baseline `A$1,108,668.28` (**+253,629.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,061.76` vs AEMO Baseline `A$42,870.81` (**-5,809.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,391,632.34` (`187.1 MWh`) vs AEMO Baseline `A$1,143,523.34` (`164.8 MWh`) (**+248,109.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.74 | 10.54 | -28.5% |
| QLD1 | 12.66 | 9.42 | -25.6% |
| SA1 | 34.47 | 28.98 | -15.9% |
| TAS1 | 14.87 | 11.60 | -22.0% |
| VIC1 | 15.78 | 12.14 | -23.0% |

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
