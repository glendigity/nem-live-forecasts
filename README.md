# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T23:45:00+11:00`
- **Published (Sydney):** `2027-01-01T23:37:26.284209+11:00` (**`+154s`** before interval start)
- **SHA-256 Digest:** `6e4a613ed90bfc4012dee976a10121e43b660b1e8315a2bbbb422ab1013668a7`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-2345.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 79.95 | **75.60** | 67.6 / 75.7 / 83.5 | +100.0 MW | +100.0 MW |
| **QLD1** | 74.01 | **75.06** | 67.3 / 75.0 / 83.3 | +100.0 MW | +100.0 MW |
| **SA1** | 75.06 | **75.89** | 66.8 / 75.6 / 86.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 83.24 | **83.41** | 74.6 / 83.3 / 92.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 81.68 | **81.15** | 72.3 / 81.0 / 90.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6444` (`v3`: 825 · `v4`: 1516 · `v5`: 4103)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,558,829.98` vs AEMO Baseline `A$2,099,797.50` (**+459,032.48**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,510,760.16` vs AEMO Baseline `A$2,055,177.50` (**+455,582.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,880.50` vs AEMO Baseline `A$72,688.95` (**-8,808.45**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,597,312.00` (`786.7 MWh`) vs AEMO Baseline `A$2,152,472.38` (`816.3 MWh`) (**+444,839.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.68 | 9.04 | -22.6% |
| QLD1 | 10.70 | 7.98 | -25.4% |
| SA1 | 26.39 | 21.35 | -19.1% |
| TAS1 | 19.18 | 13.41 | -30.1% |
| VIC1 | 22.33 | 15.93 | -28.7% |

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
