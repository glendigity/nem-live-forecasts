# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T18:40:00+11:00`
- **Published (Sydney):** `2026-12-21T18:32:11.835029+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `8e2acf57ba9b1759264e99f6af49c46b1095e3cfe209bf18abb600405c4a7fc9`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1840.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.00 | **100.82** | 91.9 / 100.6 / 110.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 85.58 | **91.21** | 84.2 / 90.7 / 99.8 | +0.0 MW | +0.0 MW |
| **SA1** | 168.43 | **206.03** | 159.4 / 199.1 / 274.8 | +0.0 MW | -100.0 MW |
| **TAS1** | 264.81 | **207.42** | 123.4 / 207.1 / 296.8 | +100.0 MW | +0.0 MW |
| **VIC1** | 297.13 | **275.00** | 185.9 / 269.6 / 383.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3406` (`v3`: 825 · `v4`: 1516 · `v5`: 1065)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,367,249.38` vs AEMO Baseline `A$1,098,337.43` (**+268,911.96**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,342,519.95` vs AEMO Baseline `A$1,073,813.84` (**+268,706.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,420.70` vs AEMO Baseline `A$44,275.35` (**-5,854.65**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,433,308.26` (`834.1 MWh`) vs AEMO Baseline `A$1,156,731.83` (`764.1 MWh`) (**+276,576.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.69 | 10.62 | -27.7% |
| QLD1 | 12.74 | 9.39 | -26.3% |
| SA1 | 34.67 | 28.63 | -17.4% |
| TAS1 | 15.03 | 11.62 | -22.6% |
| VIC1 | 15.96 | 12.28 | -23.1% |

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
