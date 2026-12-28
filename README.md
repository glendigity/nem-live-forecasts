# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T11:50:00+11:00`
- **Published (Sydney):** `2026-12-28T11:42:38.441666+11:00` (**`+142s`** before interval start)
- **SHA-256 Digest:** `4c099c4ffd76fcc89ef0c0a977af5a0176b1884238ca1de4da31a615032ef2ba`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-1150.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.98 | **71.25** | 61.2 / 70.8 / 83.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 59.06 | **62.33** | 53.8 / 61.8 / 72.6 | +0.0 MW | +0.0 MW |
| **SA1** | -39.02 | **-26.86** | -39.3 / -27.8 / -11.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 34.20 | **20.79** | 5.7 / 20.9 / 35.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 32.01 | **22.14** | 11.7 / 22.5 / 31.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5239` (`v3`: 825 · `v4`: 1516 · `v5`: 2898)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,124,686.82` vs AEMO Baseline `A$1,746,624.20` (**+378,062.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,086,332.33` vs AEMO Baseline `A$1,710,411.02` (**+375,921.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,170.58` vs AEMO Baseline `A$58,300.44` (**-7,129.86**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,126,240.77` (`245.4 MWh`) vs AEMO Baseline `A$1,761,209.08` (`382.0 MWh`) (**+365,031.69**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.46 | 9.39 | -24.6% |
| QLD1 | 10.55 | 7.93 | -24.9% |
| SA1 | 27.62 | 22.81 | -17.4% |
| TAS1 | 18.83 | 13.09 | -30.5% |
| VIC1 | 22.40 | 16.10 | -28.1% |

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
