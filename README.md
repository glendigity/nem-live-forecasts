# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T18:30:00+11:00`
- **Published (Sydney):** `2026-12-26T18:23:31.096360+11:00` (**`+89s`** before interval start)
- **SHA-256 Digest:** `924018cc980f422ec9d443ab6dd6862e3b016c26c4c2db9fc415b14f897e9cdb`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1830.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 79.96 | **80.26** | 70.0 / 80.5 / 89.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 71.58 | **78.40** | 69.0 / 77.8 / 89.6 | +0.0 MW | -100.0 MW |
| **SA1** | -6.00 | **-3.74** | -18.5 / -6.0 / 19.1 | -100.0 MW | -100.0 MW |
| **TAS1** | 90.16 | **78.10** | 41.4 / 82.7 / 101.8 | +100.0 MW | +100.0 MW |
| **VIC1** | 17.79 | **18.26** | 7.7 / 17.7 / 30.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4767` (`v3`: 825 · `v4`: 1516 · `v5`: 2426)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,937,657.92` vs AEMO Baseline `A$1,616,783.89` (**+320,874.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,903,094.03` vs AEMO Baseline `A$1,583,510.85` (**+319,583.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,918.66` vs AEMO Baseline `A$55,101.23` (**-6,182.57**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,965,840.15` (`934.2 MWh`) vs AEMO Baseline `A$1,648,595.50` (`841.3 MWh`) (**+317,244.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.83 | 9.62 | -25.0% |
| QLD1 | 10.85 | 8.12 | -25.1% |
| SA1 | 29.26 | 24.30 | -17.0% |
| TAS1 | 19.74 | 13.54 | -31.4% |
| VIC1 | 23.65 | 16.97 | -28.3% |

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
