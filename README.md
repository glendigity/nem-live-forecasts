# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T11:40:00+11:00`
- **Published (Sydney):** `2026-12-20T11:32:43.827134+11:00` (**`+137s`** before interval start)
- **SHA-256 Digest:** `914e1495ff4b814ae62359253953d8d2df03d4797c0ebe012e0b5417d4de76e8`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 51.00 | **53.35** | 45.4 / 53.0 / 62.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 40.00 | **39.48** | 32.9 / 39.4 / 46.2 | +0.0 MW | +0.0 MW |
| **SA1** | -15.45 | **-18.27** | -27.0 / -17.6 / -12.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -47.39 | **-10.96** | -42.8 / -10.2 / 19.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.35 | **-17.38** | -41.7 / -16.9 / 5.7 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3043` (`v3`: 825 · `v4`: 1516 · `v5`: 702)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,518.53` vs AEMO Baseline `A$1,075,725.09` (**+227,793.45**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,624.25` vs AEMO Baseline `A$1,053,668.36` (**+227,955.89**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,696.76` vs AEMO Baseline `A$38,856.81` (**-5,160.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,373.64` (`315.9 MWh`) vs AEMO Baseline `A$1,089,197.14` (`347.1 MWh`) (**+229,176.50**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.37 | 10.92 | -29.0% |
| QLD1 | 13.27 | 9.83 | -25.9% |
| SA1 | 36.52 | 30.83 | -15.6% |
| TAS1 | 14.58 | 11.56 | -20.7% |
| VIC1 | 15.11 | 12.25 | -18.9% |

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
