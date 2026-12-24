# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T07:55:00+11:00`
- **Published (Sydney):** `2026-12-25T07:47:44.283366+11:00` (**`+136s`** before interval start)
- **SHA-256 Digest:** `fb829b24dc2b19aa1774661d24263e1931da67acb0ebe59af8809d0aa22c2718`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0755.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.40 | **17.32** | 9.4 / 17.6 / 24.6 | +0.0 MW | +0.0 MW |
| **QLD1** | -1.32 | **-2.70** | -6.5 / -2.7 / 1.0 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-11.74** | -25.2 / -10.2 / -3.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -70.36 | **-47.79** | -68.5 / -47.5 / -28.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -66.00 | **-40.04** | -66.9 / -38.7 / -17.9 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4393` (`v3`: 825 · `v4`: 1516 · `v5`: 2052)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,891,664.47` vs AEMO Baseline `A$1,583,554.61` (**+308,109.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,859,193.07` vs AEMO Baseline `A$1,551,938.93` (**+307,254.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,705.41` vs AEMO Baseline `A$52,829.79` (**-6,124.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,905,570.43` (`286.4 MWh`) vs AEMO Baseline `A$1,604,553.52` (`299.9 MWh`) (**+301,016.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.19 | 9.76 | -26.0% |
| QLD1 | 11.40 | 8.47 | -25.6% |
| SA1 | 31.34 | 25.95 | -17.2% |
| TAS1 | 19.12 | 13.62 | -28.8% |
| VIC1 | 24.64 | 17.74 | -28.0% |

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
