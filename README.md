# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T00:25:00+11:00`
- **Published (Sydney):** `2026-12-25T00:17:13.929536+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `47ad1d688f70c522624c15cd304bd90aedb667e4827f64061d80482712bfa87b`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0025.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 73.17 | **67.38** | 58.9 / 67.5 / 75.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **65.41** | 57.9 / 65.4 / 72.8 | +0.0 MW | +0.0 MW |
| **SA1** | 46.04 | **44.07** | 31.7 / 44.4 / 55.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 33.91 | **27.93** | 12.0 / 29.0 / 40.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **26.76** | 12.3 / 25.8 / 43.6 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4305` (`v3`: 825 · `v4`: 1516 · `v5`: 1964)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,879,680.60` vs AEMO Baseline `A$1,577,111.84` (**+302,568.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,847,725.87` vs AEMO Baseline `A$1,546,062.82` (**+301,663.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,378.28` vs AEMO Baseline `A$52,527.70` (**-6,149.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,895,354.47` (`713.0 MWh`) vs AEMO Baseline `A$1,595,250.59` (`647.0 MWh`) (**+300,103.88**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.31 | 9.83 | -26.1% |
| QLD1 | 11.49 | 8.52 | -25.8% |
| SA1 | 31.85 | 26.37 | -17.2% |
| TAS1 | 19.29 | 13.71 | -28.9% |
| VIC1 | 24.94 | 17.93 | -28.1% |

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
