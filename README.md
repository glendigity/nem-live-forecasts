# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T16:40:00+11:00`
- **Published (Sydney):** `2026-12-26T16:32:55.528608+11:00` (**`+125s`** before interval start)
- **SHA-256 Digest:** `0ba3e5940b366d90d10c6cb57eec374e2d93266a70d4ff478003c3f3a516f398`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1640.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -7.56 | **-3.42** | -8.7 / -4.5 / 5.7 | -100.0 MW | +0.0 MW |
| **QLD1** | -6.60 | **-4.75** | -8.8 / -5.4 / 1.7 | -100.0 MW | -100.0 MW |
| **SA1** | -6.50 | **-7.07** | -12.1 / -7.1 / -2.1 | -100.0 MW | -100.0 MW |
| **TAS1** | 73.10 | **-6.31** | -48.2 / -6.2 / 42.6 | -17.6 MW | +0.0 MW |
| **VIC1** | -6.62 | **-6.15** | -10.5 / -6.2 / -1.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4747` (`v3`: 825 · `v4`: 1516 · `v5`: 2406)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,935,716.08` vs AEMO Baseline `A$1,614,674.08` (**+321,042.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,901,455.63` vs AEMO Baseline `A$1,581,685.85` (**+319,769.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,633.32` vs AEMO Baseline `A$54,816.21` (**-6,182.89**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,953,736.50` (`687.9 MWh`) vs AEMO Baseline `A$1,640,149.60` (`645.6 MWh`) (**+313,586.90**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.80 | 9.58 | -25.2% |
| QLD1 | 10.82 | 8.08 | -25.3% |
| SA1 | 29.37 | 24.38 | -17.0% |
| TAS1 | 19.67 | 13.53 | -31.2% |
| VIC1 | 23.74 | 17.03 | -28.3% |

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
