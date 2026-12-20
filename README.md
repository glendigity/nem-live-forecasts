# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T20:40:00+11:00`
- **Published (Sydney):** `2026-12-20T20:32:20.664759+11:00` (**`+160s`** before interval start)
- **SHA-256 Digest:** `5ce51702480c883bf7582ad69d522a0d5df019cba5cfe95fbfc8f4f0ffbf6237`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-2040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.13 | **85.33** | 75.8 / 86.0 / 93.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 85.30 | **84.03** | 77.2 / 84.1 / 90.5 | +0.0 MW | +0.0 MW |
| **SA1** | 149.01 | **129.83** | 110.0 / 130.5 / 147.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 120.25 | **113.07** | 101.2 / 113.7 / 122.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 128.18 | **120.27** | 107.8 / 120.5 / 132.2 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3154` (`v3`: 825 · `v4`: 1516 · `v5`: 813)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,340,861.48` vs AEMO Baseline `A$1,098,684.65` (**+242,176.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,317,964.45` vs AEMO Baseline `A$1,075,667.10` (**+242,297.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$35,839.95` vs AEMO Baseline `A$41,209.99` (**-5,370.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,366,211.06` (`655.1 MWh`) vs AEMO Baseline `A$1,131,346.12` (`647.7 MWh`) (**+234,864.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.09 | 10.79 | -28.5% |
| QLD1 | 13.02 | 9.68 | -25.7% |
| SA1 | 35.74 | 30.07 | -15.9% |
| TAS1 | 15.27 | 11.89 | -22.1% |
| VIC1 | 16.29 | 12.52 | -23.1% |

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
