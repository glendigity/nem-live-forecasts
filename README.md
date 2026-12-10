# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T02:50:00+11:00`
- **Published (Sydney):** `2026-12-11T02:42:09.173747+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `2f55d29b1d7df250c65fe3f29607eeb0939641e4a291d63f5919dc112aa12875`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0250.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 157.84 | **148.57** | 134.6 / 149.2 / 161.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 139.50 | **143.63** | 132.7 / 143.3 / 155.3 | +0.0 MW | +0.0 MW |
| **SA1** | 122.47 | **119.10** | 108.1 / 119.6 / 128.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 103.58 | **96.80** | 83.1 / 98.3 / 105.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 112.82 | **104.81** | 90.8 / 105.7 / 116.1 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `750`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$250,933.90` vs AEMO Baseline `A$195,714.43` (**+55,219.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$245,119.95` vs AEMO Baseline `A$190,873.53` (**+54,246.42**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,257.93` vs AEMO Baseline `A$6,937.24` (**-679.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$234,867.75` (`390.1 MWh`) vs AEMO Baseline `A$204,798.72` (`585.6 MWh`) (**+30,069.03**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.86 | 11.38 | -4.0% |
| QLD1 | 12.23 | 10.26 | -16.1% |
| SA1 | 26.29 | 16.87 | -35.9% |
| TAS1 | 12.00 | 9.57 | -20.3% |
| VIC1 | 13.47 | 10.66 | -20.8% |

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
