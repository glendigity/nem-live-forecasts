# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T12:55:00+11:00`
- **Published (Sydney):** `2027-01-01T12:48:14.630040+11:00` (**`+106s`** before interval start)
- **SHA-256 Digest:** `38f46559dd9323e14da922d58b7c8a17052ad61fdd699b878d423f90f966a524`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1255.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -7.28 | **-5.42** | -9.6 / -5.5 / -1.0 | +0.0 MW | +0.0 MW |
| **QLD1** | -7.50 | **-6.28** | -9.9 / -6.5 / -1.9 | +0.0 MW | +0.0 MW |
| **SA1** | -99.01 | **-93.79** | -136.0 / -92.9 / -52.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -30.25 | **-26.49** | -36.1 / -27.1 / -14.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -28.57 | **-25.94** | -35.7 / -26.0 / -15.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6330` (`v3`: 825 · `v4`: 1516 · `v5`: 3989)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,534,243.27` vs AEMO Baseline `A$2,091,896.90` (**+442,346.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,486,875.68` vs AEMO Baseline `A$2,047,788.17` (**+439,087.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,164.53` vs AEMO Baseline `A$72,043.99` (**-8,879.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,550,040.21` (`557.3 MWh`) vs AEMO Baseline `A$2,119,832.16` (`528.8 MWh`) (**+430,208.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.80 | 9.13 | -22.7% |
| QLD1 | 10.82 | 8.05 | -25.6% |
| SA1 | 26.50 | 21.42 | -19.2% |
| TAS1 | 19.33 | 13.50 | -30.2% |
| VIC1 | 22.38 | 16.09 | -28.1% |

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
