# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T15:40:00+11:00`
- **Published (Sydney):** `2026-12-30T15:32:14.432973+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `81e2d51a17f4e59956d36195eaa2f8da5ac6691938b206f20371aadb9ad387d0`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1540.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.98 | **85.68** | 68.8 / 83.8 / 108.6 | +0.0 MW | -100.0 MW |
| **QLD1** | 56.49 | **79.98** | 60.2 / 77.2 / 108.3 | -100.0 MW | -100.0 MW |
| **SA1** | -14.97 | **-14.92** | -22.2 / -14.8 / -8.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -21.42 | **-18.49** | -26.8 / -19.5 / -6.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -20.00 | **-20.91** | -30.4 / -20.7 / -12.2 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5827` (`v3`: 825 · `v4`: 1516 · `v5`: 3486)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,321,645.28` vs AEMO Baseline `A$1,940,925.69` (**+380,719.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,278,488.88` vs AEMO Baseline `A$1,900,602.24` (**+377,886.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,038.44` vs AEMO Baseline `A$66,625.37` (**-8,586.92**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,340,437.66` (`443.1 MWh`) vs AEMO Baseline `A$1,957,385.22` (`309.8 MWh`) (**+383,052.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.03 | 9.26 | -23.1% |
| QLD1 | 10.73 | 8.04 | -25.0% |
| SA1 | 27.30 | 22.07 | -19.1% |
| TAS1 | 20.03 | 13.67 | -31.8% |
| VIC1 | 23.55 | 16.91 | -28.2% |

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
