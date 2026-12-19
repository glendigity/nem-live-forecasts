# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T23:35:00+11:00`
- **Published (Sydney):** `2026-12-19T23:27:18.142748+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `7c9164c06fa2c0f1bd26424d9309acfab072ad62258bb13debcb7b43e3a460c0`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-2335.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 96.54 | **88.14** | 79.4 / 88.8 / 95.1 | +100.0 MW | +100.0 MW |
| **QLD1** | 84.25 | **83.21** | 76.3 / 83.4 / 89.4 | +0.0 MW | +0.0 MW |
| **SA1** | 68.47 | **67.08** | 54.8 / 67.6 / 77.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 44.01 | **53.93** | 36.8 / 53.1 / 73.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 9.68 | **41.15** | 13.3 / 39.7 / 71.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2907` (`v3`: 825 · `v4`: 1516 · `v5`: 566)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,274,882.63` vs AEMO Baseline `A$1,037,267.35` (**+237,615.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,253,980.24` vs AEMO Baseline `A$1,016,127.29` (**+237,852.96**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,965.50` vs AEMO Baseline `A$37,932.26` (**-4,966.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,291,888.77` (`639.3 MWh`) vs AEMO Baseline `A$1,076,650.37` (`856.5 MWh`) (**+215,238.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.74 | 11.14 | -29.2% |
| QLD1 | 13.64 | 10.07 | -26.2% |
| SA1 | 37.97 | 32.02 | -15.7% |
| TAS1 | 14.85 | 11.82 | -20.4% |
| VIC1 | 15.16 | 12.44 | -17.9% |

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
