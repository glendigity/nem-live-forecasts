# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T07:05:00+11:00`
- **Published (Sydney):** `2026-12-30T06:57:20.692967+11:00` (**`+160s`** before interval start)
- **SHA-256 Digest:** `f451a0db3ae045fc82a5a2bd5e1b4d6810dee0ee15004992230a639089c9b713`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0705.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.39 | **88.38** | 76.1 / 89.0 / 98.9 | +0.0 MW | +85.0 MW |
| **QLD1** | 100.55 | **88.68** | 74.3 / 89.0 / 102.0 | +0.0 MW | +0.0 MW |
| **SA1** | 42.49 | **36.82** | 21.8 / 37.5 / 49.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 6.64 | **5.03** | -3.3 / 4.6 / 14.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 6.33 | **4.55** | -1.3 / 4.5 / 10.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5730` (`v3`: 825 · `v4`: 1516 · `v5`: 3389)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,339,062.59` vs AEMO Baseline `A$1,946,028.79` (**+393,033.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,296,297.88` vs AEMO Baseline `A$1,905,878.90` (**+390,418.99**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,367.58` vs AEMO Baseline `A$64,931.95` (**-8,564.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,327,757.23` (`226.7 MWh`) vs AEMO Baseline `A$1,946,754.15` (`230.5 MWh`) (**+381,003.08**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.11 | 9.24 | -23.7% |
| QLD1 | 10.78 | 8.08 | -25.0% |
| SA1 | 27.38 | 22.11 | -19.2% |
| TAS1 | 20.02 | 13.79 | -31.1% |
| VIC1 | 23.85 | 17.13 | -28.2% |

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
