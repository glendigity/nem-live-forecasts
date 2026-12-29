# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T03:00:00+11:00`
- **Published (Sydney):** `2026-12-30T02:52:09.051825+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `0605270542c196d9ec7c16a9587abce214cedd139ee9ee3ccc9e49d881b62425`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **101.90** | 95.2 / 101.9 / 108.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 101.12 | **104.39** | 96.9 / 104.0 / 113.1 | +0.0 MW | +0.0 MW |
| **SA1** | 38.09 | **37.01** | 31.0 / 37.0 / 42.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.01 | **1.47** | -4.9 / 0.0 / 12.9 | +0.0 MW | +100.0 MW |
| **VIC1** | 0.01 | **-0.35** | -4.2 / -0.6 / 4.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5684` (`v3`: 825 · `v4`: 1516 · `v5`: 3343)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,338,065.69` vs AEMO Baseline `A$1,944,579.96` (**+393,485.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,295,409.35` vs AEMO Baseline `A$1,904,521.95` (**+390,887.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,170.90` vs AEMO Baseline `A$64,146.50` (**-7,975.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,323,334.43` (`274.4 MWh`) vs AEMO Baseline `A$1,942,215.65` (`293.8 MWh`) (**+381,118.78**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.18 | 9.29 | -23.7% |
| QLD1 | 10.82 | 8.12 | -25.0% |
| SA1 | 27.55 | 22.25 | -19.3% |
| TAS1 | 19.78 | 13.67 | -30.9% |
| VIC1 | 24.03 | 17.26 | -28.2% |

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
