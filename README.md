# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T12:45:00+11:00`
- **Published (Sydney):** `2026-12-29T12:37:24.519353+11:00` (**`+156s`** before interval start)
- **SHA-256 Digest:** `0f75f5237110a44f1298fcd30a0a203dd955a7286eaa0d959f990080fb98fff9`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1245.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 68.09 | **76.66** | 65.9 / 76.1 / 89.7 | -100.0 MW | -100.0 MW |
| **QLD1** | 68.82 | **75.75** | 66.1 / 74.7 / 89.0 | +0.0 MW | -100.0 MW |
| **SA1** | -20.00 | **-19.07** | -24.4 / -19.0 / -14.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 266.16 | **199.73** | 134.0 / 199.3 / 269.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 193.84 | **210.00** | 99.4 / 206.1 / 336.6 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5532` (`v3`: 825 · `v4`: 1516 · `v5`: 3191)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,201,768.57` vs AEMO Baseline `A$1,828,984.03` (**+372,784.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,161,303.59` vs AEMO Baseline `A$1,791,026.29` (**+370,277.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,663.39` vs AEMO Baseline `A$60,194.43` (**-7,531.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,210,088.69` (`395.2 MWh`) vs AEMO Baseline `A$1,846,160.49` (`300.1 MWh`) (**+363,928.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.19 | 9.27 | -24.0% |
| QLD1 | 10.41 | 7.87 | -24.4% |
| SA1 | 27.90 | 22.54 | -19.2% |
| TAS1 | 19.16 | 13.19 | -31.1% |
| VIC1 | 22.34 | 16.06 | -28.1% |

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
