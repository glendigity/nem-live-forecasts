# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T21:30:00+11:00`
- **Published (Sydney):** `2026-12-28T21:22:38.122825+11:00` (**`+142s`** before interval start)
- **SHA-256 Digest:** `5a3a022fb0c1fb6993fac27a235cfe0dd94a13c284dccef2afbb338b99cafb5e`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-2130.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.67 | **152.67** | 137.0 / 153.0 / 167.8 | +0.0 MW | +100.0 MW |
| **QLD1** | 161.06 | **162.22** | 146.9 / 161.7 / 179.0 | +100.0 MW | +100.0 MW |
| **SA1** | 159.02 | **158.73** | 141.9 / 158.2 / 177.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 145.40 | **134.07** | 118.0 / 134.8 / 148.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 164.96 | **159.94** | 143.7 / 159.7 / 177.1 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5350` (`v3`: 825 · `v4`: 1516 · `v5`: 3009)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,132,938.82` vs AEMO Baseline `A$1,754,157.32` (**+378,781.50**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,093,751.27` vs AEMO Baseline `A$1,717,326.00` (**+376,425.27**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,995.10` vs AEMO Baseline `A$59,148.82` (**-7,153.71**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,142,656.17` (`464.2 MWh`) vs AEMO Baseline `A$1,780,863.95` (`533.8 MWh`) (**+361,792.22**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.35 | 9.37 | -24.1% |
| QLD1 | 10.53 | 7.94 | -24.6% |
| SA1 | 28.14 | 22.70 | -19.3% |
| TAS1 | 18.62 | 12.98 | -30.3% |
| VIC1 | 22.12 | 15.93 | -28.0% |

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
