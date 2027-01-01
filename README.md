# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T12:25:00+11:00`
- **Published (Sydney):** `2027-01-01T12:18:38.327789+11:00` (**`+82s`** before interval start)
- **SHA-256 Digest:** `bd7b40e8e8b32d51f4e603d62fb3b1709ea826e9f0d0ca50e191c35a52b6624d`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1225.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -12.96 | **-7.76** | -12.0 / -8.2 / -2.2 | +0.0 MW | +0.0 MW |
| **QLD1** | -12.60 | **-9.23** | -12.9 / -9.7 / -4.1 | +0.0 MW | +0.0 MW |
| **SA1** | -25.00 | **-96.03** | -137.1 / -96.5 / -47.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -13.42 | **-11.53** | -16.8 / -12.2 / -3.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -12.60 | **-12.86** | -19.2 / -12.8 / -6.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6324` (`v3`: 825 · `v4`: 1516 · `v5`: 3983)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,533,395.16` vs AEMO Baseline `A$2,091,364.56` (**+442,030.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,486,069.23` vs AEMO Baseline `A$2,047,272.50` (**+438,796.72**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,092.54` vs AEMO Baseline `A$71,972.00` (**-8,879.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,549,161.77` (`518.9 MWh`) vs AEMO Baseline `A$2,119,244.50` (`513.5 MWh`) (**+429,917.27**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.81 | 9.14 | -22.7% |
| QLD1 | 10.83 | 8.06 | -25.6% |
| SA1 | 26.44 | 21.40 | -19.1% |
| TAS1 | 19.34 | 13.51 | -30.2% |
| VIC1 | 22.40 | 16.10 | -28.1% |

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
