# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T18:25:00+11:00`
- **Published (Sydney):** `2026-12-18T18:17:36.291105+11:00` (**`+144s`** before interval start)
- **SHA-256 Digest:** `06527248a6f2dfaf3285a70281aa0c3b91554212829768bc0c641b87b9134db1`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1825.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.92 | **96.62** | 73.7 / 95.5 / 123.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 128.80 | **138.02** | 124.8 / 136.9 / 154.8 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-8.40** | -14.1 / -8.0 / -4.2 | +0.0 MW | -100.0 MW |
| **TAS1** | -16.73 | **-14.97** | -24.9 / -15.6 / -2.9 | -100.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-18.17** | -27.1 / -17.6 / -11.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2572` (`v3`: 825 · `v4`: 1516 · `v5`: 231)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,205,333.68` vs AEMO Baseline `A$971,370.84` (**+233,962.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,186,432.58` vs AEMO Baseline `A$952,203.66` (**+234,228.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,101.38` vs AEMO Baseline `A$35,975.57` (**-4,874.18**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,200,421.68` (`488.5 MWh`) vs AEMO Baseline `A$980,189.14` (`612.0 MWh`) (**+220,232.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.42 | 11.45 | -30.3% |
| QLD1 | 14.61 | 10.63 | -27.2% |
| SA1 | 41.63 | 35.08 | -15.7% |
| TAS1 | 15.53 | 12.14 | -21.9% |
| VIC1 | 15.55 | 12.62 | -18.8% |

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
