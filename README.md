# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T00:00:00+11:00`
- **Published (Sydney):** `2026-12-29T23:52:11.295548+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `6ee25e5fe9846406392b0226e27c740d80de127f463a342cc3a5c85eb91db0c6`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.00 | **102.61** | 94.6 / 102.4 / 111.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 109.78 | **120.79** | 109.3 / 119.6 / 135.8 | +0.0 MW | +0.0 MW |
| **SA1** | 53.27 | **40.49** | 24.4 / 41.5 / 53.7 | +0.0 MW | +100.0 MW |
| **TAS1** | 73.14 | **70.92** | 64.1 / 71.3 / 76.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **-0.34** | -4.2 / -0.4 / 3.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5650` (`v3`: 825 · `v4`: 1516 · `v5`: 3309)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,334,485.41` vs AEMO Baseline `A$1,938,871.90` (**+395,613.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,291,919.70` vs AEMO Baseline `A$1,898,938.16` (**+392,981.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,988.81` vs AEMO Baseline `A$63,932.35` (**-7,943.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,332,558.28` (`336.3 MWh`) vs AEMO Baseline `A$1,949,596.26` (`341.0 MWh`) (**+382,962.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.23 | 9.32 | -23.8% |
| QLD1 | 10.82 | 8.11 | -25.0% |
| SA1 | 27.66 | 22.33 | -19.2% |
| TAS1 | 19.64 | 13.60 | -30.7% |
| VIC1 | 24.17 | 17.36 | -28.2% |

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
