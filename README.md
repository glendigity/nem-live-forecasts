# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T19:45:00+11:00`
- **Published (Sydney):** `2027-01-01T19:37:11.982148+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `3984c9da6c7eaed440eeff9765e62502f264dea3819b8252d7db084ef5b556c7`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1945.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 85.96 | **83.18** | 75.1 / 83.6 / 90.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 89.73 | **93.75** | 85.3 / 93.6 / 102.4 | +0.0 MW | +0.0 MW |
| **SA1** | 54.97 | **79.96** | 60.4 / 79.7 / 99.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 37.80 | **82.18** | 48.3 / 84.0 / 110.2 | +0.0 MW | -100.0 MW |
| **VIC1** | 15.00 | **79.47** | 43.6 / 81.6 / 107.2 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6396` (`v3`: 825 · `v4`: 1516 · `v5`: 4055)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,546,786.49` vs AEMO Baseline `A$2,099,046.95` (**+447,739.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,498,883.34` vs AEMO Baseline `A$2,054,478.42` (**+444,404.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,681.60` vs AEMO Baseline `A$72,486.27` (**-8,804.67**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,589,369.58` (`967.5 MWh`) vs AEMO Baseline `A$2,143,929.17` (`835.7 MWh`) (**+445,440.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.74 | 9.08 | -22.6% |
| QLD1 | 10.76 | 8.02 | -25.5% |
| SA1 | 26.56 | 21.49 | -19.1% |
| TAS1 | 19.30 | 13.50 | -30.1% |
| VIC1 | 22.47 | 16.03 | -28.7% |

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
