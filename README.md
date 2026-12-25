# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T00:10:00+11:00`
- **Published (Sydney):** `2026-12-26T00:02:11.613911+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `b12a6191d4e1cad4681d473ee36035962ffe838a294203893eab23ca4070ce2b`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0010.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 76.44 | **73.18** | 65.7 / 73.3 / 80.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 75.79 | **78.30** | 70.2 / 78.1 / 87.0 | +0.0 MW | +0.0 MW |
| **SA1** | 27.24 | **27.47** | 21.1 / 27.2 / 34.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -0.59 | **-1.58** | -5.9 / -1.6 / 2.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -0.56 | **-0.90** | -4.8 / -0.9 / 3.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4575` (`v3`: 825 · `v4`: 1516 · `v5`: 2234)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,917.35` vs AEMO Baseline `A$1,598,712.99` (**+308,204.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,721.93` vs AEMO Baseline `A$1,566,520.84` (**+307,201.09**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,970.48` vs AEMO Baseline `A$54,096.87` (**-6,126.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,935,519.73` (`887.0 MWh`) vs AEMO Baseline `A$1,627,910.58` (`781.2 MWh`) (**+307,609.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.08 | 9.78 | -25.3% |
| QLD1 | 11.09 | 8.27 | -25.4% |
| SA1 | 30.32 | 25.17 | -17.0% |
| TAS1 | 19.27 | 13.67 | -29.1% |
| VIC1 | 24.51 | 17.55 | -28.4% |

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
