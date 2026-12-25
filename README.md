# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T14:35:00+11:00`
- **Published (Sydney):** `2026-12-25T14:27:58.957463+11:00` (**`+122s`** before interval start)
- **SHA-256 Digest:** `a149fea82e6034ddee419847ba40c7451112d7314f7bb749b37869a904df6b4d`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1435.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.41 | **27.74** | 14.2 / 26.9 / 44.1 | +0.0 MW | +0.0 MW |
| **QLD1** | -8.00 | **-12.05** | -16.6 / -11.7 / -8.7 | +0.0 MW | +0.0 MW |
| **SA1** | -51.69 | **-44.79** | -60.1 / -45.0 / -28.5 | +0.0 MW | -100.0 MW |
| **TAS1** | -58.91 | **-60.16** | -66.9 / -60.0 / -54.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -66.00 | **-65.49** | -72.4 / -65.3 / -59.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4467` (`v3`: 825 · `v4`: 1516 · `v5`: 2126)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,609.19` vs AEMO Baseline `A$1,595,198.15` (**+310,411.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,822.10` vs AEMO Baseline `A$1,563,380.99` (**+309,441.10**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,210.43` vs AEMO Baseline `A$53,336.43` (**-6,126.01**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,921,653.63` (`577.4 MWh`) vs AEMO Baseline `A$1,616,767.32` (`485.7 MWh`) (**+304,886.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.16 | 9.80 | -25.5% |
| QLD1 | 11.22 | 8.37 | -25.4% |
| SA1 | 30.95 | 25.68 | -17.1% |
| TAS1 | 19.47 | 13.76 | -29.4% |
| VIC1 | 24.82 | 17.79 | -28.3% |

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
