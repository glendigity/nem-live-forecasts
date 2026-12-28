# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T18:10:00+11:00`
- **Published (Sydney):** `2026-12-28T18:02:09.306307+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `1caeac83ae0e951a958a40289e7563fc4eee972f593634b8174bf308b50fb3cc`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-1810.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 108.87 | **114.36** | 100.5 / 114.3 / 128.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 102.55 | **125.79** | 108.2 / 123.8 / 150.1 | +0.0 MW | +0.0 MW |
| **SA1** | 30.02 | **122.69** | 41.0 / 118.0 / 213.4 | +0.0 MW | -100.0 MW |
| **TAS1** | 93.30 | **100.83** | 88.0 / 100.1 / 116.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 100.99 | **118.77** | 98.3 / 117.3 / 144.4 | +0.0 MW | +0.0 MW |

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
