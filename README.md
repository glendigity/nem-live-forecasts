# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T18:55:00+11:00`
- **Published (Sydney):** `2026-12-24T18:47:36.506873+11:00` (**`+144s`** before interval start)
- **SHA-256 Digest:** `17096ca0b159df927bf8a28c420e9c76a2e050b63b1104312143d5c9fea5c25d`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-1855.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.06 | **72.06** | 63.9 / 71.6 / 81.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **74.89** | 66.4 / 74.1 / 85.9 | +0.0 MW | +0.0 MW |
| **SA1** | -20.00 | **-16.07** | -25.1 / -17.0 / -3.8 | +0.0 MW | -100.0 MW |
| **TAS1** | -7.85 | **-35.06** | -62.8 / -33.6 / -10.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.00 | **-36.72** | -58.5 / -35.9 / -16.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4244` (`v3`: 825 · `v4`: 1516 · `v5`: 1903)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,872,324.63` vs AEMO Baseline `A$1,575,270.12` (**+297,054.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,840,571.36` vs AEMO Baseline `A$1,544,370.12` (**+296,201.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,180.03` vs AEMO Baseline `A$52,330.33` (**-6,150.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,889,713.14` (`761.3 MWh`) vs AEMO Baseline `A$1,587,978.46` (`543.1 MWh`) (**+301,734.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.46 | 9.94 | -26.2% |
| QLD1 | 11.58 | 8.61 | -25.7% |
| SA1 | 32.22 | 26.68 | -17.2% |
| TAS1 | 19.46 | 13.81 | -29.0% |
| VIC1 | 25.20 | 18.10 | -28.2% |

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
