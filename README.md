# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T13:55:00+11:00`
- **Published (Sydney):** `2027-01-01T13:48:07.418719+11:00` (**`+113s`** before interval start)
- **SHA-256 Digest:** `63670a17a93f988a620ee7063169c8edbb58174bda2fb10e5377aca4b036a8e4`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1355.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -11.44 | **-7.77** | -12.1 / -8.1 / -2.4 | +0.0 MW | +0.0 MW |
| **QLD1** | -12.83 | **-11.13** | -15.1 / -11.4 / -6.1 | -100.0 MW | +0.0 MW |
| **SA1** | -176.00 | **-144.96** | -221.8 / -139.4 / -78.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.05 | **-14.38** | -40.1 / -12.0 / 4.7 | +0.0 MW | +100.0 MW |
| **VIC1** | -38.03 | **-42.12** | -60.2 / -41.6 / -25.0 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6340` (`v3`: 825 · `v4`: 1516 · `v5`: 3999)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,534,881.36` vs AEMO Baseline `A$2,092,958.06` (**+441,923.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,487,488.76` vs AEMO Baseline `A$2,048,816.00` (**+438,672.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,229.39` vs AEMO Baseline `A$72,108.90` (**-8,879.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,550,718.15` (`580.4 MWh`) vs AEMO Baseline `A$2,120,924.91` (`559.6 MWh`) (**+429,793.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.79 | 9.12 | -22.7% |
| QLD1 | 10.81 | 8.04 | -25.6% |
| SA1 | 26.53 | 21.45 | -19.2% |
| TAS1 | 19.32 | 13.50 | -30.1% |
| VIC1 | 22.36 | 16.07 | -28.1% |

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
