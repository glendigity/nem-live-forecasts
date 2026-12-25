# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T13:10:00+11:00`
- **Published (Sydney):** `2026-12-25T13:02:09.967140+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `fb7fe51cfd33792fbe99b0d90e10c4fe4bd51b939044f327d6cb1799a76efc0e`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.65 | **46.16** | 33.8 / 46.2 / 58.8 | +0.0 MW | +0.0 MW |
| **QLD1** | -7.32 | **-10.36** | -14.5 / -10.1 / -7.3 | +0.0 MW | +0.0 MW |
| **SA1** | -55.50 | **-52.59** | -67.2 / -52.4 / -38.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.08 | **-48.01** | -75.9 / -47.2 / -20.5 | +0.0 MW | +100.0 MW |
| **VIC1** | -68.41 | **-58.39** | -70.8 / -58.5 / -46.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4449` (`v3`: 825 · `v4`: 1516 · `v5`: 2108)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,196.77` vs AEMO Baseline `A$1,594,373.32` (**+310,823.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,418.01` vs AEMO Baseline `A$1,562,572.83` (**+309,845.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,107.36` vs AEMO Baseline `A$53,232.98` (**-6,125.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,920,524.03` (`569.7 MWh`) vs AEMO Baseline `A$1,615,836.54` (`470.3 MWh`) (**+304,687.49**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.15 | 9.79 | -25.5% |
| QLD1 | 11.27 | 8.39 | -25.5% |
| SA1 | 31.03 | 25.73 | -17.1% |
| TAS1 | 19.38 | 13.71 | -29.3% |
| VIC1 | 24.83 | 17.79 | -28.3% |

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
