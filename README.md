# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T18:00:00+11:00`
- **Published (Sydney):** `2026-12-28T17:52:09.588873+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `25a5935fd96829653d654939d8c38b08a75e2645a9b1e3cf020bf15a340a28b4`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-1800.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 112.29 | **111.42** | 98.2 / 111.8 / 123.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **117.11** | 104.3 / 115.8 / 134.5 | +0.0 MW | +0.0 MW |
| **SA1** | 18.36 | **115.14** | 37.8 / 113.3 / 192.0 | +0.0 MW | -100.0 MW |
| **TAS1** | 96.58 | **98.35** | 90.3 / 97.9 / 108.0 | +100.0 MW | +0.0 MW |
| **VIC1** | 102.94 | **113.23** | 96.7 / 111.8 / 134.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5311` (`v3`: 825 · `v4`: 1516 · `v5`: 2970)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,104,134.90` vs AEMO Baseline `A$1,740,789.21` (**+363,345.69**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,065,249.04` vs AEMO Baseline `A$1,704,116.23` (**+361,132.81**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,816.82` vs AEMO Baseline `A$58,941.08` (**-7,124.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,143,433.11` (`685.2 MWh`) vs AEMO Baseline `A$1,778,688.25` (`621.9 MWh`) (**+364,744.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.37 | 9.38 | -24.2% |
| QLD1 | 10.47 | 7.87 | -24.8% |
| SA1 | 28.17 | 22.77 | -19.2% |
| TAS1 | 18.69 | 13.00 | -30.4% |
| VIC1 | 22.21 | 15.97 | -28.1% |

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
