# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T21:30:00+11:00`
- **Published (Sydney):** `2026-12-24T21:22:14.597332+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `a943fa752fcdb951908c92f781bfea185bf3134e32745e632cf88bb0c7d4cb64`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-2130.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.20 | **65.03** | 57.8 / 64.7 / 73.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **69.18** | 61.5 / 68.7 / 78.2 | +0.0 MW | +0.0 MW |
| **SA1** | 30.48 | **29.53** | 23.6 / 29.5 / 35.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 13.65 | **12.32** | 6.4 / 12.1 / 19.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 10.33 | **10.57** | 5.6 / 10.1 / 17.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4272` (`v3`: 825 · `v4`: 1516 · `v5`: 1931)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,878,013.35` vs AEMO Baseline `A$1,577,111.84` (**+300,901.52**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,846,083.61` vs AEMO Baseline `A$1,546,062.82` (**+300,020.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,265.11` vs AEMO Baseline `A$52,414.45` (**-6,149.34**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,898,549.39` (`740.1 MWh`) vs AEMO Baseline `A$1,598,086.10` (`647.0 MWh`) (**+300,463.29**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.40 | 9.89 | -26.2% |
| QLD1 | 11.54 | 8.57 | -25.7% |
| SA1 | 32.06 | 26.54 | -17.2% |
| TAS1 | 19.41 | 13.78 | -29.0% |
| VIC1 | 25.12 | 18.05 | -28.1% |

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
