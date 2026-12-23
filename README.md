# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T06:40:00+11:00`
- **Published (Sydney):** `2026-12-24T06:32:53.361673+11:00` (**`+127s`** before interval start)
- **SHA-256 Digest:** `7698ad5e36782a3a2d523b80ca5d24e27b8ec9e385b11895bd1f019a17194dfb`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-0640.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.02 | **94.83** | 84.4 / 95.3 / 104.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 101.49 | **99.82** | 89.1 / 100.0 / 109.8 | +0.0 MW | +0.0 MW |
| **SA1** | 43.05 | **41.14** | 32.2 / 41.3 / 49.2 | +100.0 MW | +0.0 MW |
| **TAS1** | 72.85 | **21.84** | -2.4 / 20.6 / 51.5 | +0.0 MW | +100.0 MW |
| **VIC1** | 7.06 | **5.98** | 1.5 / 5.9 / 10.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4106` (`v3`: 825 · `v4`: 1516 · `v5`: 1765)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,859,613.53` vs AEMO Baseline `A$1,559,992.95` (**+299,620.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,828,938.05` vs AEMO Baseline `A$1,529,694.34` (**+299,243.71**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,295.25` vs AEMO Baseline `A$51,413.27` (**-6,118.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,856,080.17` (`369.3 MWh`) vs AEMO Baseline `A$1,566,639.29` (`321.4 MWh`) (**+289,440.88**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.46 | 9.89 | -26.5% |
| QLD1 | 11.57 | 8.62 | -25.5% |
| SA1 | 32.85 | 27.14 | -17.4% |
| TAS1 | 19.51 | 13.79 | -29.3% |
| VIC1 | 25.57 | 18.32 | -28.3% |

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
