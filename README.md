# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T09:40:00+11:00`
- **Published (Sydney):** `2026-12-25T09:32:26.484507+11:00` (**`+154s`** before interval start)
- **SHA-256 Digest:** `62e8cf6306510c5691514448c464963f7748c92e34090f64549617383d779fa0`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0940.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.40 | **27.79** | 19.8 / 26.7 / 39.5 | +0.0 MW | +0.0 MW |
| **QLD1** | -5.53 | **-7.92** | -11.8 / -7.7 / -4.5 | +0.0 MW | +0.0 MW |
| **SA1** | -49.49 | **-34.23** | -61.0 / -32.7 / -12.2 | +0.0 MW | -100.0 MW |
| **TAS1** | -72.69 | **-69.81** | -86.5 / -68.8 / -56.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -68.03 | **-77.05** | -111.4 / -73.0 / -55.1 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4415` (`v3`: 825 · `v4`: 1516 · `v5`: 2074)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,895,498.56` vs AEMO Baseline `A$1,585,080.20` (**+310,418.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,862,885.49` vs AEMO Baseline `A$1,553,431.18` (**+309,454.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,835.57` vs AEMO Baseline `A$52,960.59` (**-6,125.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,910,421.52` (`417.0 MWh`) vs AEMO Baseline `A$1,605,832.34` (`330.6 MWh`) (**+304,589.17**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.18 | 9.77 | -25.9% |
| QLD1 | 11.35 | 8.44 | -25.6% |
| SA1 | 31.21 | 25.86 | -17.1% |
| TAS1 | 19.19 | 13.68 | -28.8% |
| VIC1 | 24.75 | 17.77 | -28.2% |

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
