# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T20:15:00+11:00`
- **Published (Sydney):** `2026-12-30T20:07:10.406404+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `6b811092cf1bdd765b035547d1b019a3bf509805bff0ea509ccc3b664bf6c97f`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-2015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.28 | **110.52** | 99.5 / 109.3 / 125.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 218.50 | **182.32** | 145.5 / 181.9 / 222.4 | +0.0 MW | +0.0 MW |
| **SA1** | 84.03 | **89.51** | 77.2 / 88.9 / 103.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 89.24 | **92.66** | 83.5 / 92.0 / 103.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 81.68 | **87.52** | 75.7 / 86.9 / 101.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5883` (`v3`: 825 · `v4`: 1516 · `v5`: 3542)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,344,910.62` vs AEMO Baseline `A$1,952,628.75` (**+392,281.87**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,300,900.00` vs AEMO Baseline `A$1,911,453.07` (**+389,446.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,521.99` vs AEMO Baseline `A$67,133.68` (**-8,611.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,388,183.25` (`812.7 MWh`) vs AEMO Baseline `A$1,994,010.83` (`710.9 MWh`) (**+394,172.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.15 | 9.34 | -23.1% |
| QLD1 | 10.95 | 8.14 | -25.7% |
| SA1 | 27.10 | 21.92 | -19.1% |
| TAS1 | 20.00 | 13.72 | -31.4% |
| VIC1 | 23.41 | 16.82 | -28.2% |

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
