# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T23:30:00+11:00`
- **Published (Sydney):** `2026-12-24T23:22:14.245011+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `ca132bd2b762c56ad58c761e80c40832f4a98cc2019d44ac1250bf022bfc0847`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-2330.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.00 | **65.59** | 59.6 / 65.1 / 73.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 60.07 | **64.92** | 58.8 / 64.4 / 72.7 | +0.0 MW | +0.0 MW |
| **SA1** | 31.50 | **30.96** | 24.7 / 30.9 / 37.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 16.52 | **13.39** | 4.0 / 13.2 / 23.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **15.85** | 7.2 / 15.3 / 26.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4294` (`v3`: 825 · `v4`: 1516 · `v5`: 1953)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,879,680.60` vs AEMO Baseline `A$1,577,111.84` (**+302,568.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,847,725.87` vs AEMO Baseline `A$1,546,062.82` (**+301,663.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,343.97` vs AEMO Baseline `A$52,493.39` (**-6,149.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,896,461.61` (`713.0 MWh`) vs AEMO Baseline `A$1,596,865.05` (`647.0 MWh`) (**+299,596.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.34 | 9.85 | -26.1% |
| QLD1 | 11.51 | 8.54 | -25.8% |
| SA1 | 31.92 | 26.43 | -17.2% |
| TAS1 | 19.32 | 13.73 | -28.9% |
| VIC1 | 25.00 | 17.97 | -28.1% |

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
