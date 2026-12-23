# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T03:15:00+11:00`
- **Published (Sydney):** `2026-12-24T03:07:10.112242+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `d066138d0fcc29a4cc38b624b542855871913e313134bff8ad66e344a1b4987e`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-0315.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 101.89 | **98.06** | 90.4 / 98.2 / 105.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 102.98 | **105.00** | 96.7 / 104.8 / 113.9 | +100.0 MW | +100.0 MW |
| **SA1** | 33.78 | **34.04** | 27.0 / 33.8 / 41.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.15 | **7.21** | -11.6 / 6.4 / 30.2 | +0.0 MW | +100.0 MW |
| **VIC1** | -8.01 | **-5.67** | -10.5 / -6.1 / 0.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4065` (`v3`: 825 · `v4`: 1516 · `v5`: 1724)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,847,103.79` vs AEMO Baseline `A$1,546,036.47` (**+301,067.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,816,639.78` vs AEMO Baseline `A$1,515,912.86` (**+300,726.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,117.88` vs AEMO Baseline `A$51,224.49` (**-6,106.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,855,435.50` (`565.2 MWh`) vs AEMO Baseline `A$1,565,497.97` (`494.5 MWh`) (**+289,937.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.55 | 9.96 | -26.5% |
| QLD1 | 11.64 | 8.67 | -25.5% |
| SA1 | 33.14 | 27.37 | -17.4% |
| TAS1 | 19.29 | 13.76 | -28.7% |
| VIC1 | 25.81 | 18.50 | -28.3% |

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
