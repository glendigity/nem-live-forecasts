# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T18:00:00+11:00`
- **Published (Sydney):** `2026-12-19T17:52:08.549650+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `12238a051e8dfeb3d5a2ef7274c92b4324c42aaa8bbea1b8d57b718be36c1fcb`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1800.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.24 | **82.34** | 69.9 / 82.4 / 94.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.00 | **81.89** | 71.2 / 81.4 / 94.2 | +0.0 MW | +0.0 MW |
| **SA1** | -7.01 | **-7.81** | -13.9 / -7.4 / -3.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.78 | **-4.50** | -18.2 / -5.2 / 11.8 | -100.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-10.04** | -17.5 / -10.5 / -1.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2842` (`v3`: 825 · `v4`: 1516 · `v5`: 501)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,262,143.38` vs AEMO Baseline `A$1,036,422.70` (**+225,720.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,241,590.99` vs AEMO Baseline `A$1,015,512.32` (**+226,078.68**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,675.28` vs AEMO Baseline `A$37,632.70` (**-4,957.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,277,986.73` (`651.0 MWh`) vs AEMO Baseline `A$1,060,283.81` (`728.3 MWh`) (**+217,702.91**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.95 | 11.28 | -29.3% |
| QLD1 | 13.85 | 10.21 | -26.3% |
| SA1 | 38.68 | 32.64 | -15.6% |
| TAS1 | 15.00 | 11.94 | -20.4% |
| VIC1 | 15.30 | 12.56 | -17.9% |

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
