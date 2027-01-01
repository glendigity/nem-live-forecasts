# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T07:30:00+11:00`
- **Published (Sydney):** `2027-01-02T07:22:17.085573+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `3bce14bfb42a396f311f9d49dc2b9ea04409607a6cd9334307fc66c974c28ef7`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0730.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 1.29 | **3.53** | -2.0 / 3.2 / 10.0 | +0.0 MW | +100.0 MW |
| **QLD1** | -5.00 | **-6.65** | -11.4 / -6.5 / -2.5 | +0.0 MW | +0.0 MW |
| **SA1** | 17.23 | **4.21** | -11.6 / 4.8 / 18.4 | +0.0 MW | +100.0 MW |
| **TAS1** | 29.55 | **28.35** | 8.8 / 28.3 / 48.4 | -100.0 MW | +0.0 MW |
| **VIC1** | 27.56 | **17.56** | 3.4 / 17.2 / 33.1 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6533` (`v3`: 825 · `v4`: 1516 · `v5`: 4192)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,598,233.27` vs AEMO Baseline `A$2,125,403.16` (**+472,830.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,549,557.81` vs AEMO Baseline `A$2,080,383.16` (**+469,174.65**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,911.61` vs AEMO Baseline `A$74,393.37` (**-9,481.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,604,954.02` (`179.9 MWh`) vs AEMO Baseline `A$2,155,352.41` (`415.9 MWh`) (**+449,601.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.62 | 8.97 | -22.8% |
| QLD1 | 10.63 | 7.92 | -25.5% |
| SA1 | 26.11 | 21.12 | -19.1% |
| TAS1 | 19.01 | 13.29 | -30.1% |
| VIC1 | 22.13 | 15.78 | -28.7% |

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
