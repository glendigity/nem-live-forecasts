# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T05:45:00+11:00`
- **Published (Sydney):** `2027-01-01T05:37:12.432549+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `73b921b809b90ee30d05d0bf54e954c41f568e8afb5244ed147f2e4ebb670958`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0545.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 75.28 | **80.32** | 70.3 / 79.9 / 91.9 | +100.0 MW | +0.0 MW |
| **QLD1** | 67.81 | **76.41** | 67.4 / 75.9 / 86.8 | +0.0 MW | +0.0 MW |
| **SA1** | 71.80 | **77.57** | 65.9 / 77.1 / 90.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.14 | **75.81** | 66.6 / 75.5 / 86.3 | +100.0 MW | +0.0 MW |
| **VIC1** | 73.33 | **78.28** | 67.7 / 78.0 / 90.1 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6260` (`v3`: 825 · `v4`: 1516 · `v5`: 3919)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,482,583.58` vs AEMO Baseline `A$2,050,191.00` (**+432,392.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,436,171.67` vs AEMO Baseline `A$2,006,872.47` (**+429,299.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,658.32` vs AEMO Baseline `A$71,598.74` (**-8,940.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,501,420.70` (`528.6 MWh`) vs AEMO Baseline `A$2,099,029.15` (`753.5 MWh`) (**+402,391.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 9.16 | -22.8% |
| QLD1 | 10.87 | 8.09 | -25.6% |
| SA1 | 26.40 | 21.46 | -18.7% |
| TAS1 | 19.41 | 13.49 | -30.5% |
| VIC1 | 22.55 | 16.20 | -28.1% |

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
