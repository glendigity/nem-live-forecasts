# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T10:15:00+11:00`
- **Published (Sydney):** `2026-12-19T10:07:17.469766+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `226c07a9ef68ec886dfbd8ae5b791b6d708304dddb4afe2ae1bac7debd456091`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 100.46 | **107.81** | 96.1 / 106.8 / 122.6 | +100.0 MW | +0.0 MW |
| **QLD1** | 80.73 | **81.88** | 72.4 / 81.5 / 92.3 | +0.0 MW | +0.0 MW |
| **SA1** | -15.45 | **-19.38** | -35.8 / -18.0 / -7.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -47.26 | **-58.53** | -79.9 / -57.4 / -40.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-59.72** | -77.9 / -58.1 / -46.2 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2756` (`v3`: 825 · `v4`: 1516 · `v5`: 415)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,242,818.52` vs AEMO Baseline `A$1,021,125.85` (**+221,692.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,222,941.39` vs AEMO Baseline `A$1,000,974.06` (**+221,967.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,863.70` vs AEMO Baseline `A$36,843.65` (**-4,979.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,247,360.08` (`145.5 MWh`) vs AEMO Baseline `A$1,028,186.24` (`112.5 MWh`) (**+219,173.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.11 | 11.22 | -30.4% |
| QLD1 | 14.03 | 10.27 | -26.8% |
| SA1 | 39.53 | 33.28 | -15.8% |
| TAS1 | 15.13 | 11.93 | -21.2% |
| VIC1 | 15.52 | 12.61 | -18.7% |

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
