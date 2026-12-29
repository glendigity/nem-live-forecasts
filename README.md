# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T23:00:00+11:00`
- **Published (Sydney):** `2026-12-29T22:52:09.398364+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `f21bb3ae5863f8e3a26d7716f9e71a331bbf775c07f9c641c0704b3a68977b13`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-2300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.24 | **97.16** | 84.3 / 96.1 / 113.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 118.58 | **134.01** | 116.1 / 132.6 / 156.2 | +0.0 MW | +0.0 MW |
| **SA1** | 53.20 | **44.30** | 27.6 / 45.0 / 58.8 | +0.0 MW | +100.0 MW |
| **TAS1** | 50.11 | **45.44** | 32.8 / 46.0 / 56.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **-0.07** | -4.0 / -0.2 / 4.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5639` (`v3`: 825 · `v4`: 1516 · `v5`: 3298)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,332,194.40` vs AEMO Baseline `A$1,932,337.90` (**+399,856.50**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,289,699.23` vs AEMO Baseline `A$1,892,482.08` (**+397,217.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,932.95` vs AEMO Baseline `A$63,871.07` (**-7,938.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,328,335.64` (`366.6 MWh`) vs AEMO Baseline `A$1,946,070.05` (`408.8 MWh`) (**+382,265.59**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.24 | 9.32 | -23.9% |
| QLD1 | 10.80 | 8.10 | -25.0% |
| SA1 | 27.70 | 22.36 | -19.3% |
| TAS1 | 19.64 | 13.60 | -30.7% |
| VIC1 | 24.21 | 17.39 | -28.2% |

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
