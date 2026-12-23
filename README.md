# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T14:05:00+11:00`
- **Published (Sydney):** `2026-12-23T13:57:35.115255+11:00` (**`+145s`** before interval start)
- **SHA-256 Digest:** `f4928c8bf79ab84badf949f10cb284e248279b702a9222a5e200114259c941e8`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1405.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.85 | **102.98** | 88.3 / 101.8 / 121.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **56.37** | 41.8 / 56.7 / 69.7 | +0.0 MW | +0.0 MW |
| **SA1** | -9.11 | **-10.95** | -16.7 / -10.6 / -6.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.14 | **-6.32** | -30.0 / -9.4 / 30.0 | +0.0 MW | +100.0 MW |
| **VIC1** | -0.56 | **-6.53** | -15.3 / -6.0 / 0.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3907` (`v3`: 825 · `v4`: 1516 · `v5`: 1566)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,821,566.30` vs AEMO Baseline `A$1,536,345.39` (**+285,220.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,791,899.12` vs AEMO Baseline `A$1,507,048.51` (**+284,850.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,519.92` vs AEMO Baseline `A$50,595.46` (**-6,075.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,847,250.52` (`583.0 MWh`) vs AEMO Baseline `A$1,557,513.00` (`300.8 MWh`) (**+289,737.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.72 | 10.02 | -26.9% |
| QLD1 | 11.77 | 8.75 | -25.7% |
| SA1 | 34.24 | 28.23 | -17.5% |
| TAS1 | 17.76 | 13.86 | -21.9% |
| VIC1 | 26.69 | 19.04 | -28.7% |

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
