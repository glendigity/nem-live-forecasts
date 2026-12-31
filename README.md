# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T18:25:00+11:00`
- **Published (Sydney):** `2026-12-31T18:18:11.388188+11:00` (**`+109s`** before interval start)
- **SHA-256 Digest:** `abc29970bbe753afed7831d29ed43cb750bcbee6d50f8d4e5fb931faab51f818`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1825.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.78 | **84.84** | 74.0 / 84.5 / 96.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 113.93 | **138.44** | 116.5 / 136.6 / 165.7 | +100.0 MW | +0.0 MW |
| **SA1** | -57.05 | **-39.76** | -60.9 / -42.4 / -10.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -17.45 | **-8.18** | -22.7 / -13.0 / 22.7 | +0.0 MW | -100.0 MW |
| **VIC1** | -16.43 | **-14.60** | -20.9 / -14.8 / -7.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6128` (`v3`: 825 · `v4`: 1516 · `v5`: 3787)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,445,492.70` vs AEMO Baseline `A$2,039,903.87` (**+405,588.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,399,628.61` vs AEMO Baseline `A$1,996,872.37` (**+402,756.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,633.79` vs AEMO Baseline `A$70,487.32` (**-8,853.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,480,431.27` (`893.1 MWh`) vs AEMO Baseline `A$2,081,096.45` (`890.1 MWh`) (**+399,334.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.97 | 9.25 | -22.7% |
| QLD1 | 10.97 | 8.18 | -25.5% |
| SA1 | 26.80 | 21.78 | -18.7% |
| TAS1 | 19.69 | 13.67 | -30.6% |
| VIC1 | 22.88 | 16.44 | -28.1% |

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
