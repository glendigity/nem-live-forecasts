# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T12:05:00+11:00`
- **Published (Sydney):** `2026-12-18T11:57:52.509798+11:00` (**`+128s`** before interval start)
- **SHA-256 Digest:** `e2b73d09253aa0a32c804833b566487c646448de39f05a5813aef9461c91dedb`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1205.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 91.34 | **95.08** | 84.0 / 94.3 / 108.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 87.14 | **90.33** | 81.0 / 89.8 / 101.2 | +0.0 MW | +0.0 MW |
| **SA1** | -36.00 | **-43.89** | -58.8 / -42.2 / -34.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -26.79 | **-23.04** | -34.4 / -23.5 / -10.0 | +0.0 MW | -100.0 MW |
| **VIC1** | -24.93 | **-26.53** | -36.1 / -26.3 / -17.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2495` (`v3`: 825 · `v4`: 1516 · `v5`: 154)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,178,582.93` vs AEMO Baseline `A$962,105.51` (**+216,477.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,160,310.16` vs AEMO Baseline `A$943,535.26` (**+216,774.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,221.22` vs AEMO Baseline `A$35,103.68` (**-4,882.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,181,862.98` (`216.9 MWh`) vs AEMO Baseline `A$965,883.77` (`222.1 MWh`) (**+215,979.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.35 | 11.27 | -31.1% |
| QLD1 | 14.31 | 10.51 | -26.5% |
| SA1 | 42.81 | 36.02 | -15.9% |
| TAS1 | 15.54 | 12.03 | -22.6% |
| VIC1 | 15.77 | 12.69 | -19.5% |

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
