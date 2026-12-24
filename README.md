# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T19:10:00+11:00`
- **Published (Sydney):** `2026-12-24T19:02:30.278131+11:00` (**`+150s`** before interval start)
- **SHA-256 Digest:** `d1c9d06957a6be4c85971ea21af30f8eea0e5eb332b5f3d2608113d2bceb7c4c`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-1910.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.00 | **68.89** | 61.8 / 68.4 / 77.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **74.00** | 66.1 / 73.2 / 84.2 | +0.0 MW | +0.0 MW |
| **SA1** | -20.00 | **-12.24** | -25.1 / -14.2 / 7.0 | +0.0 MW | -100.0 MW |
| **TAS1** | -6.49 | **-10.75** | -20.7 / -10.3 / -2.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.10 | **-10.96** | -18.5 / -10.4 / -5.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4249` (`v3`: 825 · `v4`: 1516 · `v5`: 1908)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,872,470.54` vs AEMO Baseline `A$1,575,416.04` (**+297,054.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,840,692.28` vs AEMO Baseline `A$1,544,491.04` (**+296,201.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,197.68` vs AEMO Baseline `A$52,348.04` (**-6,150.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,890,704.64` (`784.4 MWh`) vs AEMO Baseline `A$1,586,305.12` (`566.1 MWh`) (**+304,399.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.45 | 9.93 | -26.2% |
| QLD1 | 11.58 | 8.60 | -25.7% |
| SA1 | 32.19 | 26.65 | -17.2% |
| TAS1 | 19.48 | 13.83 | -29.0% |
| VIC1 | 25.22 | 18.11 | -28.2% |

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
