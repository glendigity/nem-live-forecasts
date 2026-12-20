# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T18:20:00+11:00`
- **Published (Sydney):** `2026-12-20T18:12:12.346964+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `e217a3a7f5ab2070580e0115e362a3cff9f8e6c0b9561c2b73ed25306de5f7e1`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1820.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 61.64 | **70.81** | 57.2 / 70.7 / 85.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 55.53 | **69.21** | 55.9 / 68.8 / 83.8 | +0.0 MW | -100.0 MW |
| **SA1** | -3.50 | **80.55** | 25.2 / 80.5 / 131.0 | +0.0 MW | -100.0 MW |
| **TAS1** | 85.20 | **81.86** | 67.6 / 82.8 / 92.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 16.47 | **77.44** | 44.2 / 78.1 / 107.2 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3125` (`v3`: 825 · `v4`: 1516 · `v5`: 784)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,316,811.22` vs AEMO Baseline `A$1,083,665.40` (**+233,145.82**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,294,130.86` vs AEMO Baseline `A$1,060,806.18` (**+233,324.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$34,420.77` vs AEMO Baseline `A$39,579.76` (**-5,158.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,361,471.47` (`890.1 MWh`) vs AEMO Baseline `A$1,124,565.23` (`786.0 MWh`) (**+236,906.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.18 | 10.87 | -28.4% |
| QLD1 | 13.11 | 9.74 | -25.7% |
| SA1 | 35.84 | 30.27 | -15.5% |
| TAS1 | 15.31 | 11.91 | -22.2% |
| VIC1 | 16.31 | 12.57 | -23.0% |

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
