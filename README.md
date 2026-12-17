# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T03:55:00+11:00`
- **Published (Sydney):** `2026-12-18T03:47:11.953938+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `a385a6b5753dd3841c4816f8bad50ae91558711cb0ac619d0c563bfd24931289`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0355.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 107.38 | **109.06** | 101.0 / 108.6 / 118.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **111.82** | 103.4 / 111.2 / 122.0 | +0.0 MW | +0.0 MW |
| **SA1** | 70.74 | **72.65** | 61.6 / 72.5 / 83.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 41.47 | **44.02** | 35.5 / 43.2 / 55.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **3.38** | -4.1 / 1.9 / 15.5 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2404` (`v3`: 825 · `v4`: 1516 · `v5`: 63)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,176,036.50` vs AEMO Baseline `A$944,074.03` (**+231,962.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,158,316.46` vs AEMO Baseline `A$926,070.46` (**+232,246.00**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,582.23` vs AEMO Baseline `A$34,396.29` (**-4,814.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,160,122.45` (`181.0 MWh`) vs AEMO Baseline `A$949,598.80` (`402.0 MWh`) (**+210,523.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.71 | 11.42 | -31.6% |
| QLD1 | 14.59 | 10.70 | -26.7% |
| SA1 | 43.85 | 36.89 | -15.9% |
| TAS1 | 15.72 | 12.13 | -22.9% |
| VIC1 | 15.97 | 12.85 | -19.6% |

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
