# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T11:00:00+11:00`
- **Published (Sydney):** `2026-12-29T10:52:11.677004+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `8c6a62c10cf454800d2acbd881d4bb5e9b8cce04858e500cd435e1a95524c79f`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1100.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.01 | **84.55** | 74.2 / 83.8 / 97.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 74.89 | **77.95** | 69.0 / 77.3 / 89.3 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-8.21** | -14.1 / -8.1 / -2.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.10 | **35.94** | 12.7 / 35.5 / 61.1 | +0.0 MW | +100.0 MW |
| **VIC1** | 35.42 | **15.47** | -11.5 / 15.5 / 42.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5509` (`v3`: 825 · `v4`: 1516 · `v5`: 3168)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,197,234.41` vs AEMO Baseline `A$1,823,652.87` (**+373,581.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,156,922.38` vs AEMO Baseline `A$1,785,885.82` (**+371,036.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,560.91` vs AEMO Baseline `A$59,980.79` (**-7,419.89**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,225,205.52` (`371.3 MWh`) vs AEMO Baseline `A$1,858,846.17` (`241.4 MWh`) (**+366,359.35**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.22 | 9.28 | -24.0% |
| QLD1 | 10.42 | 7.89 | -24.4% |
| SA1 | 27.99 | 22.62 | -19.2% |
| TAS1 | 19.00 | 13.11 | -31.0% |
| VIC1 | 22.12 | 15.91 | -28.1% |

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
