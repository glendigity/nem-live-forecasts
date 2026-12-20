# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T06:20:00+11:00`
- **Published (Sydney):** `2026-12-21T06:13:13.989833+11:00` (**`+107s`** before interval start)
- **SHA-256 Digest:** `ee045fd9da982620055a7da4b3357cca236721ada812a40743e6114d19feec26`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0620.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **99.98** | 90.0 / 100.2 / 109.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 87.36 | **87.99** | 79.8 / 88.0 / 96.1 | +100.0 MW | +100.0 MW |
| **SA1** | 100.49 | **100.50** | 89.1 / 100.3 / 112.4 | +100.0 MW | +0.0 MW |
| **TAS1** | 100.61 | **102.37** | 90.1 / 101.7 / 116.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 99.04 | **97.57** | 86.5 / 97.7 / 108.2 | +40.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3265` (`v3`: 825 · `v4`: 1516 · `v5`: 924)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,372,854.64` vs AEMO Baseline `A$1,115,931.95` (**+256,922.69**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,349,575.72` vs AEMO Baseline `A$1,092,722.73` (**+256,852.99**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,899.32` vs AEMO Baseline `A$42,674.90` (**-5,775.58**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,365,614.26` (`274.4 MWh`) vs AEMO Baseline `A$1,129,685.60` (`439.8 MWh`) (**+235,928.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.81 | 10.57 | -28.6% |
| QLD1 | 12.71 | 9.45 | -25.6% |
| SA1 | 34.81 | 29.27 | -15.9% |
| TAS1 | 14.92 | 11.63 | -22.1% |
| VIC1 | 15.91 | 12.25 | -23.0% |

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
