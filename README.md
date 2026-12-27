# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T20:05:00+11:00`
- **Published (Sydney):** `2026-12-27T19:57:14.984590+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `22a055252cf1937094bf70a5a0881a8a40a19268fa67eca5b62472ff9cda394c`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-2005.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.47 | **106.91** | 97.5 / 107.2 / 115.9 | +100.0 MW | +100.0 MW |
| **QLD1** | 105.53 | **112.83** | 102.8 / 112.1 / 125.0 | +100.0 MW | +0.0 MW |
| **SA1** | 111.22 | **113.31** | 99.2 / 112.7 / 129.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 105.63 | **103.04** | 91.4 / 103.3 / 113.8 | +100.0 MW | +0.0 MW |
| **VIC1** | 112.58 | **111.04** | 99.7 / 110.9 / 123.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5061` (`v3`: 825 · `v4`: 1516 · `v5`: 2720)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,028,383.65` vs AEMO Baseline `A$1,683,651.89` (**+344,731.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,991,233.17` vs AEMO Baseline `A$1,648,255.38` (**+342,977.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,508.28` vs AEMO Baseline `A$56,983.48` (**-6,475.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,085,899.88` (`949.4 MWh`) vs AEMO Baseline `A$1,741,109.69` (`866.4 MWh`) (**+344,790.19**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.57 | 9.47 | -24.7% |
| QLD1 | 10.67 | 8.00 | -25.0% |
| SA1 | 28.09 | 23.33 | -17.0% |
| TAS1 | 19.13 | 13.28 | -30.6% |
| VIC1 | 22.75 | 16.41 | -27.9% |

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
