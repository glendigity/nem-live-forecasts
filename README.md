# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T14:50:00+11:00`
- **Published (Sydney):** `2026-12-27T14:42:46.720651+11:00` (**`+134s`** before interval start)
- **SHA-256 Digest:** `dbf7d56c6a2e21c7e6f346dc744d59eb1b521a8581c9416f3b9557f30e39b237`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-1450.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 29.44 | **33.92** | 21.6 / 33.8 / 47.0 | +0.0 MW | -100.0 MW |
| **QLD1** | 24.11 | **25.38** | 12.0 / 25.2 / 39.9 | -100.0 MW | -100.0 MW |
| **SA1** | -5.00 | **5.91** | -7.1 / 4.7 / 22.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 26.61 | **28.89** | 21.6 / 28.1 / 38.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 25.06 | **24.77** | 17.3 / 24.8 / 31.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5002` (`v3`: 825 · `v4`: 1516 · `v5`: 2661)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,022,296.85` vs AEMO Baseline `A$1,677,569.24` (**+344,727.60**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,985,768.99` vs AEMO Baseline `A$1,643,016.40` (**+342,752.59**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,694.93` vs AEMO Baseline `A$56,138.36` (**-6,443.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,037,791.67` (`659.6 MWh`) vs AEMO Baseline `A$1,698,273.57` (`406.3 MWh`) (**+339,518.10**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.52 | 9.41 | -24.8% |
| QLD1 | 10.59 | 7.93 | -25.2% |
| SA1 | 28.31 | 23.48 | -17.1% |
| TAS1 | 19.19 | 13.24 | -31.0% |
| VIC1 | 22.89 | 16.46 | -28.1% |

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
