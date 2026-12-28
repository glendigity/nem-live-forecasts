# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T21:00:00+11:00`
- **Published (Sydney):** `2026-12-28T20:52:08.042474+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `ecd08cd828e1f2d387e68675fb65a09d3fb40ff90960bc83df379590a9ad46cd`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-2100.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 149.35 | **147.41** | 134.0 / 147.0 / 162.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 149.99 | **169.46** | 152.3 / 167.3 / 193.0 | +0.0 MW | +0.0 MW |
| **SA1** | 148.39 | **154.20** | 138.9 / 153.3 / 172.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 111.13 | **115.25** | 102.7 / 114.4 / 131.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 152.90 | **156.63** | 141.0 / 155.6 / 175.7 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5345` (`v3`: 825 · `v4`: 1516 · `v5`: 3004)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,126,521.59` vs AEMO Baseline `A$1,753,109.64` (**+373,411.95**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,087,375.70` vs AEMO Baseline `A$1,716,286.66` (**+371,089.04**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,992.38` vs AEMO Baseline `A$59,134.47` (**-7,142.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,143,881.68` (`509.4 MWh`) vs AEMO Baseline `A$1,782,090.36` (`542.8 MWh`) (**+361,791.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.35 | 9.38 | -24.1% |
| QLD1 | 10.53 | 7.94 | -24.6% |
| SA1 | 28.16 | 22.71 | -19.3% |
| TAS1 | 18.63 | 12.98 | -30.3% |
| VIC1 | 22.13 | 15.94 | -28.0% |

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
