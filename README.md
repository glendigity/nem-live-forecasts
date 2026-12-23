# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T14:00:00+11:00`
- **Published (Sydney):** `2026-12-23T13:52:10.349999+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `8667224fde5550de207ba41d2aebf172bc323476fa698198b7085bd740e42591`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1400.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.00 | **101.59** | 88.3 / 100.9 / 117.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 45.07 | **47.65** | 36.3 / 46.6 / 62.5 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-9.88** | -15.3 / -9.5 / -5.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 25.03 | **0.86** | -24.3 / 0.6 / 27.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.10 | **-7.49** | -14.2 / -7.3 / -1.5 | +0.0 MW | +0.0 MW |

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
