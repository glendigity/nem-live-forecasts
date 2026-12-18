# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T14:20:00+11:00`
- **Published (Sydney):** `2026-12-18T14:12:09.435124+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `49a68d0182562c325b7d94eeed977dd977d5b12417b8ad0df81ce0d3aaced4ed`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1420.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -35.54 | **78.63** | 21.6 / 81.7 / 119.8 | +100.0 MW | -100.0 MW |
| **QLD1** | 100.73 | **101.97** | 91.4 / 101.6 / 113.6 | +0.0 MW | +0.0 MW |
| **SA1** | -15.46 | **-17.32** | -26.8 / -16.3 / -11.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -52.39 | **-40.99** | -64.1 / -43.1 / -11.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -49.03 | **-45.41** | -58.6 / -45.2 / -32.9 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2524` (`v3`: 825 · `v4`: 1516 · `v5`: 183)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,177,832.24` vs AEMO Baseline `A$972,824.19` (**+205,008.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,159,484.48` vs AEMO Baseline `A$954,006.03` (**+205,478.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,609.79` vs AEMO Baseline `A$35,456.29` (**-4,846.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,183,838.14` (`286.1 MWh`) vs AEMO Baseline `A$975,530.83` (`371.3 MWh`) (**+208,307.31**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.24 | 11.23 | -30.8% |
| QLD1 | 14.28 | 10.46 | -26.7% |
| SA1 | 42.40 | 35.69 | -15.8% |
| TAS1 | 15.58 | 12.06 | -22.6% |
| VIC1 | 15.68 | 12.65 | -19.3% |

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
