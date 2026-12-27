# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T12:55:00+11:00`
- **Published (Sydney):** `2026-12-27T12:48:26.353814+11:00` (**`+94s`** before interval start)
- **SHA-256 Digest:** `55ac6d8177521535faf9f2d0c0b81fa29e76776495fddac9e712beded903e79b`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-1255.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -3.91 | **-0.29** | -5.0 / -0.8 / 6.1 | +0.0 MW | +0.0 MW |
| **QLD1** | -3.10 | **-4.36** | -8.2 / -4.4 / -0.5 | +0.0 MW | +0.0 MW |
| **SA1** | -15.45 | **-14.91** | -24.2 / -15.1 / -5.1 | +0.0 MW | -100.0 MW |
| **TAS1** | 12.92 | **10.09** | -2.6 / 9.9 / 23.5 | +0.0 MW | -100.0 MW |
| **VIC1** | 12.05 | **7.50** | -1.5 / 7.7 / 15.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4980` (`v3`: 825 · `v4`: 1516 · `v5`: 2639)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,021,867.45` vs AEMO Baseline `A$1,677,516.43` (**+344,351.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,985,604.07` vs AEMO Baseline `A$1,643,096.92` (**+342,507.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,608.50` vs AEMO Baseline `A$56,049.71` (**-6,441.21**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,035,228.27` (`449.2 MWh`) vs AEMO Baseline `A$1,699,107.65` (`283.4 MWh`) (**+336,120.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.56 | 9.44 | -24.8% |
| QLD1 | 10.63 | 7.95 | -25.2% |
| SA1 | 28.42 | 23.56 | -17.1% |
| TAS1 | 19.24 | 13.26 | -31.1% |
| VIC1 | 22.98 | 16.52 | -28.1% |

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
