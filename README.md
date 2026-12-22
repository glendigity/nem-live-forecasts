# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T02:25:00+11:00`
- **Published (Sydney):** `2026-12-23T02:17:36.412905+11:00` (**`+144s`** before interval start)
- **SHA-256 Digest:** `19c88c35ab9447538e1f0538812846322d2cd60b2375dc4e3cd239ded6e31d55`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0225.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 100.50 | **95.45** | 87.9 / 95.5 / 102.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 96.50 | **97.58** | 90.9 / 97.4 / 104.7 | +0.0 MW | +0.0 MW |
| **SA1** | 77.65 | **72.29** | 55.5 / 73.4 / 85.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 81.36 | **78.58** | 70.1 / 78.9 / 85.8 | +0.0 MW | -100.0 MW |
| **VIC1** | 85.12 | **81.96** | 72.5 / 82.1 / 90.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3774` (`v3`: 825 · `v4`: 1516 · `v5`: 1433)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,315.68` vs AEMO Baseline `A$1,541,639.38` (**+292,676.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,805,526.64` vs AEMO Baseline `A$1,513,014.40` (**+292,512.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,259.96` vs AEMO Baseline `A$49,296.09` (**-6,036.13**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,810,444.05` (`28.1 MWh`) vs AEMO Baseline `A$1,528,161.81` (`76.4 MWh`) (**+282,282.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.93 | 10.11 | -27.4% |
| QLD1 | 11.95 | 8.87 | -25.8% |
| SA1 | 35.27 | 29.02 | -17.7% |
| TAS1 | 17.91 | 14.02 | -21.7% |
| VIC1 | 27.42 | 19.51 | -28.9% |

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
