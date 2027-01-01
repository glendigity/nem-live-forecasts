# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T17:50:00+11:00`
- **Published (Sydney):** `2027-01-01T17:42:35.212009+11:00` (**`+145s`** before interval start)
- **SHA-256 Digest:** `5024d539eebe8d0fafb2e133d2085d895ab0ce2b0c2c7ef6f35b8f370842b85d`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1750.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -4.32 | **6.08** | -1.9 / 4.4 / 19.3 | +0.0 MW | -100.0 MW |
| **QLD1** | -4.51 | **17.93** | 2.3 / 14.7 / 43.3 | -100.0 MW | +0.0 MW |
| **SA1** | -19.71 | **-12.96** | -22.3 / -13.6 / -1.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -10.03 | **-1.03** | -15.3 / -4.3 / 24.3 | +0.0 MW | -100.0 MW |
| **VIC1** | -10.01 | **-7.59** | -13.1 / -7.8 / -1.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6372` (`v3`: 825 · `v4`: 1516 · `v5`: 4031)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,545,355.75` vs AEMO Baseline `A$2,097,871.36` (**+447,484.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,497,585.21` vs AEMO Baseline `A$2,053,482.25` (**+444,102.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,554.40` vs AEMO Baseline `A$72,361.22` (**-8,806.82**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,561,139.62` (`895.4 MWh`) vs AEMO Baseline `A$2,125,843.47` (`753.9 MWh`) (**+435,296.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.75 | 9.10 | -22.6% |
| QLD1 | 10.76 | 8.02 | -25.5% |
| SA1 | 26.61 | 21.54 | -19.1% |
| TAS1 | 19.33 | 13.51 | -30.1% |
| VIC1 | 22.52 | 16.06 | -28.7% |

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
