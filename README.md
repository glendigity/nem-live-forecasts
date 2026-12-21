# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T03:10:00+11:00`
- **Published (Sydney):** `2026-12-22T03:02:28.003871+11:00` (**`+152s`** before interval start)
- **SHA-256 Digest:** `31d4710c78a4b8ab7359476b26a13b0e18b0e8fc5ac141140083d9d22f19d36e`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-0310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 110.81 | **102.56** | 91.2 / 103.1 / 112.3 | +0.0 MW | +100.0 MW |
| **QLD1** | 93.09 | **93.15** | 84.2 / 93.2 / 101.7 | +0.0 MW | +0.0 MW |
| **SA1** | 58.00 | **57.94** | 45.5 / 57.2 / 72.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 20.49 | **23.94** | 12.2 / 21.8 / 41.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 19.18 | **6.95** | -4.7 / 6.4 / 20.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3511` (`v3`: 825 · `v4`: 1516 · `v5`: 1170)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,500,019.68` vs AEMO Baseline `A$1,240,168.29` (**+259,851.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,474,596.77` vs AEMO Baseline `A$1,214,895.50` (**+259,701.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,740.82` vs AEMO Baseline `A$44,737.51` (**-5,996.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,509,238.90` (`281.1 MWh`) vs AEMO Baseline `A$1,261,381.62` (`336.0 MWh`) (**+247,857.28**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.48 | 10.44 | -27.9% |
| QLD1 | 12.46 | 9.21 | -26.1% |
| SA1 | 34.23 | 28.18 | -17.7% |
| TAS1 | 16.32 | 12.52 | -23.3% |
| VIC1 | 17.79 | 13.12 | -26.3% |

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
