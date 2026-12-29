# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T17:25:00+11:00`
- **Published (Sydney):** `2026-12-29T17:17:08.835502+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `3233b74ec78e4b4bd7551d7430b1c980be36f462621bd7f208867da60fbbd680`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1725.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 92.34 | **91.90** | 79.0 / 92.0 / 104.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 141.59 | **173.15** | 142.5 / 170.6 / 212.3 | +0.0 MW | -100.0 MW |
| **SA1** | -39.02 | **-28.81** | -41.8 / -30.4 / -10.6 | -100.0 MW | +0.0 MW |
| **TAS1** | 73.12 | **182.34** | 58.1 / 164.6 / 367.5 | +100.0 MW | +0.0 MW |
| **VIC1** | 2.21 | **251.06** | 49.2 / 216.7 / 498.9 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5580` (`v3`: 825 · `v4`: 1516 · `v5`: 3239)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,234,116.63` vs AEMO Baseline `A$1,854,834.17` (**+379,282.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,192,843.81` vs AEMO Baseline `A$1,815,995.28` (**+376,848.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$54,312.44` vs AEMO Baseline `A$61,895.48` (**-7,583.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,251,892.50` (`521.3 MWh`) vs AEMO Baseline `A$1,880,119.57` (`608.3 MWh`) (**+371,772.93**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.16 | 9.26 | -23.8% |
| QLD1 | 10.53 | 7.94 | -24.6% |
| SA1 | 27.78 | 22.45 | -19.2% |
| TAS1 | 19.35 | 13.37 | -30.9% |
| VIC1 | 23.16 | 16.61 | -28.3% |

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
