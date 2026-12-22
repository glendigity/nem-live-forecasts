# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T14:35:00+11:00`
- **Published (Sydney):** `2026-12-22T14:27:13.462217+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `d16550331c08d26b83a35dcb5f086016d9bde1d0ec010b274393a41b2a2c50e8`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1435.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 100.05 | **100.31** | 86.6 / 100.9 / 112.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 90.65 | **92.57** | 81.8 / 92.6 / 103.6 | +0.0 MW | +0.0 MW |
| **SA1** | 30.02 | **81.92** | 9.2 / 71.9 / 187.9 | +0.0 MW | -100.0 MW |
| **TAS1** | 0.10 | **35.78** | -5.1 / 28.5 / 101.4 | +0.0 MW | -100.0 MW |
| **VIC1** | -16.02 | **22.70** | -7.5 / 17.8 / 66.7 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3635` (`v3`: 825 · `v4`: 1516 · `v5`: 1294)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,536,168.46` vs AEMO Baseline `A$1,285,855.31` (**+250,313.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,509,631.79` vs AEMO Baseline `A$1,259,365.44` (**+250,266.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,468.38` vs AEMO Baseline `A$45,420.53` (**-5,952.14**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,546,477.91` (`394.1 MWh`) vs AEMO Baseline `A$1,288,337.15` (`236.6 MWh`) (**+258,140.75**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.22 | 10.25 | -27.9% |
| QLD1 | 12.17 | 9.01 | -25.9% |
| SA1 | 33.46 | 27.52 | -17.8% |
| TAS1 | 16.69 | 12.84 | -23.1% |
| VIC1 | 18.99 | 13.69 | -27.9% |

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
