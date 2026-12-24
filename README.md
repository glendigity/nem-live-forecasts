# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T06:10:00+11:00`
- **Published (Sydney):** `2026-12-25T06:02:14.066657+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `5dc2fc8036f78b98099de245578cda97a677cbbbf76a8d526b56e502027e33e4`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0610.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 45.44 | **65.07** | 46.6 / 64.9 / 84.7 | +100.0 MW | +0.0 MW |
| **QLD1** | 42.80 | **61.23** | 45.8 / 60.7 / 77.9 | +0.0 MW | +0.0 MW |
| **SA1** | 24.02 | **24.31** | 16.7 / 24.4 / 31.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 16.41 | **10.97** | 2.3 / 11.6 / 17.3 | +100.0 MW | +100.0 MW |
| **VIC1** | 15.50 | **14.43** | 7.8 / 14.5 / 20.6 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4375` (`v3`: 825 · `v4`: 1516 · `v5`: 2034)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,889,184.06` vs AEMO Baseline `A$1,582,143.45` (**+307,040.60**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,856,870.99` vs AEMO Baseline `A$1,550,794.43` (**+306,076.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,616.66` vs AEMO Baseline `A$52,751.92` (**-6,135.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,894,195.73` (`357.8 MWh`) vs AEMO Baseline `A$1,593,591.54` (`355.0 MWh`) (**+300,604.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.19 | 9.75 | -26.1% |
| QLD1 | 11.39 | 8.46 | -25.7% |
| SA1 | 31.44 | 26.03 | -17.2% |
| TAS1 | 19.16 | 13.64 | -28.8% |
| VIC1 | 24.70 | 17.78 | -28.0% |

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
