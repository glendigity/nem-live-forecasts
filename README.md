# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T15:15:00+11:00`
- **Published (Sydney):** `2027-01-01T15:08:55.216387+11:00` (**`+65s`** before interval start)
- **SHA-256 Digest:** `9b0125114ba827af1b619386ec5ad853317633dc2e0cae060262181d3bf67e8b`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1515.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -5.82 | **-4.86** | -9.2 / -5.0 / -0.2 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.00 | **-6.46** | -10.8 / -6.6 / -1.6 | +0.0 MW | +0.0 MW |
| **SA1** | -124.85 | **-91.95** | -137.5 / -88.4 / -55.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.04 | **-60.54** | -91.4 / -61.3 / -23.3 | +0.0 MW | +100.0 MW |
| **VIC1** | -95.88 | **-49.27** | -76.9 / -48.4 / -24.5 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6350` (`v3`: 825 · `v4`: 1516 · `v5`: 4009)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,535,349.33` vs AEMO Baseline `A$2,094,292.42` (**+441,056.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,487,923.40` vs AEMO Baseline `A$2,050,092.02` (**+437,831.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,273.80` vs AEMO Baseline `A$72,153.31` (**-8,879.51**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,551,197.20` (`577.6 MWh`) vs AEMO Baseline `A$2,122,245.33` (`579.9 MWh`) (**+428,951.87**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.78 | 9.11 | -22.6% |
| QLD1 | 10.79 | 8.03 | -25.6% |
| SA1 | 26.56 | 21.48 | -19.1% |
| TAS1 | 19.30 | 13.49 | -30.1% |
| VIC1 | 22.35 | 16.06 | -28.1% |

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
