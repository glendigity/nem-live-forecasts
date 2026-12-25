# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T18:05:00+11:00`
- **Published (Sydney):** `2026-12-25T17:57:57.917571+11:00` (**`+123s`** before interval start)
- **SHA-256 Digest:** `14f680415b1b2476b4ea4925ade9accd533a031c3feeb99577a51491b1e47b5d`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1805.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 20.00 | **30.13** | 11.7 / 29.6 / 50.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 18.48 | **29.45** | 14.7 / 27.3 / 50.8 | -100.0 MW | -100.0 MW |
| **SA1** | -20.00 | **-11.43** | -22.0 / -11.9 / 0.6 | +0.0 MW | -100.0 MW |
| **TAS1** | -7.31 | **-32.03** | -55.0 / -31.0 / -11.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -34.55 | **-34.49** | -43.5 / -34.3 / -26.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4507` (`v3`: 825 · `v4`: 1516 · `v5`: 2166)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,482.68` vs AEMO Baseline `A$1,596,105.31` (**+310,377.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,528.93` vs AEMO Baseline `A$1,564,163.15` (**+309,365.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,595.01` vs AEMO Baseline `A$53,721.33` (**-6,126.32**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,922,725.12` (`731.1 MWh`) vs AEMO Baseline `A$1,618,469.12` (`600.9 MWh`) (**+304,256.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.16 | 9.85 | -25.2% |
| QLD1 | 11.14 | 8.32 | -25.3% |
| SA1 | 30.72 | 25.50 | -17.0% |
| TAS1 | 19.41 | 13.74 | -29.2% |
| VIC1 | 24.79 | 17.74 | -28.4% |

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
