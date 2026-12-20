# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T10:10:00+11:00`
- **Published (Sydney):** `2026-12-21T10:02:44.035803+11:00` (**`+136s`** before interval start)
- **SHA-256 Digest:** `0e706923219a005b31ae7702a16d5ee7e973cfbb2842a8d576143024b591c5ce`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1010.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 29.97 | **34.95** | 23.3 / 34.9 / 46.7 | +0.0 MW | +0.0 MW |
| **QLD1** | -2.02 | **11.00** | 1.6 / 8.6 / 27.7 | +0.0 MW | +0.0 MW |
| **SA1** | -4.59 | **10.88** | -0.7 / 8.5 / 30.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 16.03 | **15.63** | 1.5 / 15.0 / 31.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **12.59** | 3.2 / 12.4 / 22.6 | +0.0 MW | +100.0 MW |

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
