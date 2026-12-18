# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T13:55:00+11:00`
- **Published (Sydney):** `2026-12-18T13:47:59.858088+11:00` (**`+121s`** before interval start)
- **SHA-256 Digest:** `fd7416f777b27366e212428c072c9bb64862619b54a06b54f4fcb8ec5165c6f5`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1355.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 81.47 | **88.97** | 74.9 / 87.8 / 106.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.09 | **98.08** | 87.2 / 97.2 / 111.5 | +0.0 MW | +0.0 MW |
| **SA1** | -17.52 | **-26.51** | -46.0 / -23.7 / -16.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -47.11 | **-44.49** | -64.4 / -45.1 / -22.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-47.91** | -58.9 / -47.1 / -39.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2518` (`v3`: 825 · `v4`: 1516 · `v5`: 177)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,179,014.76` vs AEMO Baseline `A$972,517.38` (**+206,497.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,160,717.00` vs AEMO Baseline `A$953,740.88` (**+206,976.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,530.29` vs AEMO Baseline `A$35,385.13` (**-4,854.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,182,834.25` (`240.0 MWh`) vs AEMO Baseline `A$972,135.69` (`332.9 MWh`) (**+210,698.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.26 | 11.22 | -31.0% |
| QLD1 | 14.30 | 10.48 | -26.7% |
| SA1 | 42.48 | 35.76 | -15.8% |
| TAS1 | 15.55 | 12.06 | -22.5% |
| VIC1 | 15.71 | 12.66 | -19.4% |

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
