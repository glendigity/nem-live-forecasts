# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T19:30:00+11:00`
- **Published (Sydney):** `2026-12-22T19:22:18.479539+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `72d74e466b68754c8b0a9a3e7c8f1a98d518353d186b8676e328c4757239f5d1`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1930.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **127.14** | 113.2 / 126.3 / 143.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.39 | **115.83** | 103.8 / 114.9 / 130.7 | +0.0 MW | +0.0 MW |
| **SA1** | 67.50 | **161.12** | 74.4 / 153.0 / 262.8 | +100.0 MW | +0.0 MW |
| **TAS1** | 70.02 | **71.99** | 55.3 / 71.7 / 89.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 71.97 | **387.97** | 163.7 / 350.5 / 656.4 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3692` (`v3`: 825 · `v4`: 1516 · `v5`: 1351)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,681,042.04` vs AEMO Baseline `A$1,405,516.78` (**+275,525.26**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,653,352.81` vs AEMO Baseline `A$1,377,869.29` (**+275,483.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,082.29` vs AEMO Baseline `A$48,063.36` (**-5,981.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,725,128.09` (`819.6 MWh`) vs AEMO Baseline `A$1,441,956.25` (`685.2 MWh`) (**+283,171.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.11 | 10.23 | -27.5% |
| QLD1 | 12.06 | 8.97 | -25.6% |
| SA1 | 35.28 | 29.09 | -17.5% |
| TAS1 | 17.83 | 13.81 | -22.5% |
| VIC1 | 24.00 | 17.39 | -27.5% |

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
