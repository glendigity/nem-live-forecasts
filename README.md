# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T14:05:00+11:00`
- **Published (Sydney):** `2026-12-19T13:57:40.711472+11:00` (**`+140s`** before interval start)
- **SHA-256 Digest:** `fc18e0a8fc5c6de61e4b2bc97b0721c46b177926a70a7586edc8ee388b5005a3`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1405.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.05 | **81.18** | 70.5 / 80.9 / 92.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 70.75 | **72.75** | 63.9 / 72.4 / 82.8 | +0.0 MW | +0.0 MW |
| **SA1** | -55.50 | **-73.74** | -105.0 / -69.8 / -54.5 | -100.0 MW | +0.0 MW |
| **TAS1** | -53.38 | **-50.22** | -58.9 / -50.9 / -39.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -50.11 | **-45.20** | -54.2 / -45.3 / -35.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2797` (`v3`: 825 · `v4`: 1516 · `v5`: 456)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,261,900.96` vs AEMO Baseline `A$1,038,858.23` (**+223,042.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,241,740.50` vs AEMO Baseline `A$1,018,398.11` (**+223,342.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,211.49` vs AEMO Baseline `A$37,121.37` (**-4,909.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,263,740.17` (`306.4 MWh`) vs AEMO Baseline `A$1,045,014.77` (`313.2 MWh`) (**+218,725.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.04 | 11.25 | -29.9% |
| QLD1 | 13.92 | 10.21 | -26.7% |
| SA1 | 39.16 | 33.00 | -15.7% |
| TAS1 | 15.08 | 11.97 | -20.6% |
| VIC1 | 15.45 | 12.64 | -18.2% |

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
