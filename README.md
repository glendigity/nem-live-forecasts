# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T22:15:00+11:00`
- **Published (Sydney):** `2026-12-20T22:07:17.815305+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `ad4ede4fa37175a2d28c33d31f5dbcb21fd946aa9785099f4af0c1d0d508c335`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-2215.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 95.10 | **87.62** | 80.4 / 88.0 / 93.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 84.05 | **84.31** | 78.5 / 84.3 / 90.0 | +0.0 MW | +0.0 MW |
| **SA1** | 95.00 | **92.77** | 83.0 / 92.8 / 102.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 86.61 | **83.22** | 75.9 / 83.6 / 89.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 91.74 | **88.48** | 80.6 / 88.6 / 95.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3172` (`v3`: 825 · `v4`: 1516 · `v5`: 831)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,356,137.57` vs AEMO Baseline `A$1,101,928.82` (**+254,208.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,333,090.54` vs AEMO Baseline `A$1,078,877.93` (**+254,212.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$35,930.37` vs AEMO Baseline `A$41,379.16` (**-5,448.79**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,367,294.52` (`492.4 MWh`) vs AEMO Baseline `A$1,130,018.75` (`611.5 MWh`) (**+237,275.77**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.06 | 10.77 | -28.5% |
| QLD1 | 12.98 | 9.64 | -25.7% |
| SA1 | 35.61 | 29.94 | -15.9% |
| TAS1 | 15.23 | 11.87 | -22.1% |
| VIC1 | 16.24 | 12.50 | -23.0% |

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
