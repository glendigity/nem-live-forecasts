# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T20:15:00+11:00`
- **Published (Sydney):** `2026-12-31T20:07:09.642807+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `5654bee72e6d67488f588f0322974901ee3067e461d399726fa6bcb62712545d`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-2015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.92 | **86.97** | 76.8 / 87.0 / 97.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 115.15 | **116.46** | 103.8 / 116.7 / 128.4 | +0.0 MW | +0.0 MW |
| **SA1** | 54.68 | **63.17** | 49.8 / 62.8 / 77.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 38.16 | **49.35** | 36.1 / 47.3 / 68.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 10.50 | **27.98** | 10.1 / 24.3 / 56.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6151` (`v3`: 825 · `v4`: 1516 · `v5`: 3810)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,455,426.18` vs AEMO Baseline `A$2,039,951.91` (**+415,474.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,409,364.27` vs AEMO Baseline `A$1,996,791.72` (**+412,572.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,693.86` vs AEMO Baseline `A$70,551.73` (**-8,857.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,491,987.00` (`908.3 MWh`) vs AEMO Baseline `A$2,091,696.88` (`925.2 MWh`) (**+400,290.12**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.97 | 9.26 | -22.7% |
| QLD1 | 10.97 | 8.18 | -25.4% |
| SA1 | 26.76 | 21.77 | -18.7% |
| TAS1 | 19.64 | 13.66 | -30.5% |
| VIC1 | 22.83 | 16.41 | -28.1% |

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
