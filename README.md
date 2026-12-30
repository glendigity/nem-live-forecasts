# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T13:50:00+11:00`
- **Published (Sydney):** `2026-12-30T13:42:10.582998+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `fd0a5cd7c45702d32fcdea02b93bba337dbcaf4647fbc3fcc630332f9277dbf8`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 85.50 | **94.61** | 82.1 / 93.6 / 110.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 74.14 | **83.44** | 71.5 / 81.5 / 101.7 | -100.0 MW | -100.0 MW |
| **SA1** | -15.45 | **-16.56** | -22.0 / -16.3 / -12.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-7.46** | -13.2 / -7.7 / -0.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -12.11 | **-11.39** | -18.6 / -11.4 / -4.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5809` (`v3`: 825 · `v4`: 1516 · `v5`: 3468)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,334,872.15` vs AEMO Baseline `A$1,944,004.68` (**+390,867.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,291,899.08` vs AEMO Baseline `A$1,903,756.22` (**+388,142.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$57,677.65` vs AEMO Baseline `A$66,285.10` (**-8,607.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,340,078.73` (`274.1 MWh`) vs AEMO Baseline `A$1,957,505.12` (`240.7 MWh`) (**+382,573.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.04 | 9.25 | -23.2% |
| QLD1 | 10.71 | 8.04 | -25.0% |
| SA1 | 27.38 | 22.13 | -19.2% |
| TAS1 | 20.01 | 13.70 | -31.6% |
| VIC1 | 23.60 | 16.96 | -28.1% |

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
