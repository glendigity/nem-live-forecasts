# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T11:25:00+11:00`
- **Published (Sydney):** `2027-01-01T11:23:47.178102+11:00` (**`+-227s`** before interval start)
- **SHA-256 Digest:** `de959bdb20fcc452ea1251159bd4f5f054b2d132c960f14fb5d97ca1c8ed29f1`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -5.17 | **-0.85** | -5.2 / -1.4 / 5.2 | +0.0 MW | +0.0 MW |
| **QLD1** | -7.26 | **-6.95** | -10.8 / -7.2 / -2.4 | +0.0 MW | +0.0 MW |
| **SA1** | -25.00 | **-107.73** | -197.5 / -100.4 / -27.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -13.38 | **-10.68** | -16.3 / -11.5 / -2.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -12.60 | **-12.21** | -19.0 / -12.3 / -5.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6318` (`v3`: 825 · `v4`: 1516 · `v5`: 3977)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,533,030.91` vs AEMO Baseline `A$2,091,088.06` (**+441,942.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,485,721.64` vs AEMO Baseline `A$2,047,004.34` (**+438,717.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,031.45` vs AEMO Baseline `A$71,910.90` (**-8,879.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,548,753.09` (`503.5 MWh`) vs AEMO Baseline `A$2,118,915.24` (`505.8 MWh`) (**+429,837.85**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.82 | 9.14 | -22.7% |
| QLD1 | 10.83 | 8.06 | -25.6% |
| SA1 | 26.41 | 21.37 | -19.1% |
| TAS1 | 19.36 | 13.50 | -30.2% |
| VIC1 | 22.42 | 16.11 | -28.2% |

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
