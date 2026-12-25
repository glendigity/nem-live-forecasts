# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T01:40:00+11:00`
- **Published (Sydney):** `2026-12-26T01:32:12.258170+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `6ee12d5b797d70e9a66878ff3a6cbeddddc9829723d85789132e6f067eb9f200`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.02 | **78.21** | 71.4 / 78.2 / 85.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 77.82 | **83.06** | 75.1 / 82.6 / 92.3 | +0.0 MW | +0.0 MW |
| **SA1** | 30.02 | **30.75** | 24.0 / 30.4 / 38.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.40 | **-0.03** | -4.0 / -0.2 / 4.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -0.56 | **-1.30** | -5.0 / -1.3 / 2.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4590` (`v3`: 825 · `v4`: 1516 · `v5`: 2249)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,907,968.69` vs AEMO Baseline `A$1,599,764.32` (**+308,204.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,874,756.60` vs AEMO Baseline `A$1,567,555.50` (**+307,201.09**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,006.00` vs AEMO Baseline `A$54,132.40` (**-6,126.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,936,346.84` (`868.9 MWh`) vs AEMO Baseline `A$1,628,845.78` (`763.1 MWh`) (**+307,501.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.06 | 9.75 | -25.3% |
| QLD1 | 11.05 | 8.25 | -25.4% |
| SA1 | 30.23 | 25.09 | -17.0% |
| TAS1 | 19.23 | 13.66 | -28.9% |
| VIC1 | 24.43 | 17.49 | -28.4% |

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
