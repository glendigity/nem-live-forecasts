# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T01:55:00+11:00`
- **Published (Sydney):** `2026-12-22T01:47:10.768091+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `397bafe096a8d68ad88c243b73367fef9991560f2c85526676b39c237ca6a726`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-0155.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 111.69 | **104.19** | 94.3 / 104.5 / 113.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 93.83 | **94.66** | 87.1 / 94.6 / 102.2 | +0.0 MW | +0.0 MW |
| **SA1** | 82.64 | **82.03** | 71.3 / 81.9 / 92.5 | +0.0 MW | +100.0 MW |
| **TAS1** | 52.68 | **48.35** | 39.9 / 48.4 / 56.1 | +0.0 MW | +100.0 MW |
| **VIC1** | 15.00 | **13.49** | 7.9 / 13.3 / 19.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3494` (`v3`: 825 · `v4`: 1516 · `v5`: 1153)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,499,300.59` vs AEMO Baseline `A$1,235,479.54` (**+263,821.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,473,921.43` vs AEMO Baseline `A$1,210,316.98` (**+263,604.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,719.30` vs AEMO Baseline `A$44,714.15` (**-5,994.85**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,503,266.80` (`295.2 MWh`) vs AEMO Baseline `A$1,256,619.31` (`438.9 MWh`) (**+246,647.49**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.51 | 10.47 | -27.9% |
| QLD1 | 12.51 | 9.25 | -26.1% |
| SA1 | 34.36 | 28.28 | -17.7% |
| TAS1 | 16.34 | 12.54 | -23.2% |
| VIC1 | 17.81 | 13.15 | -26.1% |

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
