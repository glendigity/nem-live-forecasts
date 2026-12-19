# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T21:25:00+11:00`
- **Published (Sydney):** `2026-12-19T21:17:38.046017+11:00` (**`+142s`** before interval start)
- **SHA-256 Digest:** `e895326c79c878e41a2afb0538a1ae56e74fbb31ad73260a0363f67a2f004af4`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-2125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.51 | **96.02** | 87.0 / 96.4 / 104.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 87.51 | **89.20** | 82.2 / 89.1 / 96.5 | +100.0 MW | +0.0 MW |
| **SA1** | 69.74 | **69.24** | 60.1 / 69.3 / 77.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 50.50 | **50.20** | 45.0 / 50.0 / 56.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **18.18** | 11.8 / 17.1 / 27.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2883` (`v3`: 825 · `v4`: 1516 · `v5`: 542)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,269,143.10` vs AEMO Baseline `A$1,037,267.35` (**+231,875.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,248,324.05` vs AEMO Baseline `A$1,016,127.29` (**+232,196.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,901.26` vs AEMO Baseline `A$37,860.88` (**-4,959.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,294,349.64` (`729.7 MWh`) vs AEMO Baseline `A$1,076,598.90` (`856.5 MWh`) (**+217,750.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.80 | 11.20 | -29.2% |
| QLD1 | 13.72 | 10.12 | -26.2% |
| SA1 | 38.23 | 32.25 | -15.7% |
| TAS1 | 14.90 | 11.88 | -20.3% |
| VIC1 | 15.19 | 12.50 | -17.7% |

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
