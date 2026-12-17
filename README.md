# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T09:00:00+11:00`
- **Published (Sydney):** `2026-12-18T08:52:28.606894+11:00` (**`+152s`** before interval start)
- **SHA-256 Digest:** `cda07850ffb2d43224e926c1ea382f4b0574a55d230d8ebff91399af43e17d05`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0900.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.27 | **86.58** | 74.8 / 85.6 / 101.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.89 | **77.03** | 68.3 / 76.5 / 87.4 | +0.0 MW | +0.0 MW |
| **SA1** | -20.00 | **-19.19** | -26.9 / -19.0 / -12.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -16.86 | **-13.77** | -20.9 / -14.2 / -5.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-10.53** | -19.5 / -11.0 / -0.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2462` (`v3`: 825 · `v4`: 1516 · `v5`: 121)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,178,293.52` vs AEMO Baseline `A$953,123.61` (**+225,169.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,160,238.06` vs AEMO Baseline `A$934,770.03` (**+225,468.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,936.65` vs AEMO Baseline `A$34,800.84` (**-4,864.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,177,460.44` (`84.8 MWh`) vs AEMO Baseline `A$960,474.37` (`189.6 MWh`) (**+216,986.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.50 | 11.31 | -31.5% |
| QLD1 | 14.40 | 10.57 | -26.6% |
| SA1 | 43.18 | 36.31 | -15.9% |
| TAS1 | 15.63 | 12.06 | -22.8% |
| VIC1 | 15.88 | 12.76 | -19.7% |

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
