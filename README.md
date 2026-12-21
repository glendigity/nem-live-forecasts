# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T06:15:00+11:00`
- **Published (Sydney):** `2026-12-22T06:07:15.718152+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `93f48c166c67e13f62e18eb0e319bdac422c7247aa9c0fd3c07196b96a2e7811`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-0615.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 117.04 | **105.74** | 92.5 / 106.5 / 116.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 101.49 | **98.03** | 87.0 / 98.4 / 107.6 | +0.0 MW | +0.0 MW |
| **SA1** | 48.98 | **46.01** | 30.0 / 46.1 / 60.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 11.12 | **16.88** | 7.0 / 14.7 / 33.6 | -100.0 MW | -100.0 MW |
| **VIC1** | 10.50 | **13.47** | 4.0 / 12.3 / 26.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3545` (`v3`: 825 · `v4`: 1516 · `v5`: 1204)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,509,772.39` vs AEMO Baseline `A$1,257,172.85` (**+252,599.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,484,134.06` vs AEMO Baseline `A$1,231,602.56` (**+252,531.50**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,801.38` vs AEMO Baseline `A$44,801.07` (**-5,999.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,512,244.80` (`248.1 MWh`) vs AEMO Baseline `A$1,262,347.44` (`197.3 MWh`) (**+249,897.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.43 | 10.36 | -28.2% |
| QLD1 | 12.36 | 9.14 | -26.0% |
| SA1 | 33.95 | 27.97 | -17.6% |
| TAS1 | 16.25 | 12.47 | -23.2% |
| VIC1 | 17.72 | 13.07 | -26.2% |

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
