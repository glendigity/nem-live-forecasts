# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T11:00:00+11:00`
- **Published (Sydney):** `2026-12-10T10:52:08.592816+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `658d11494801e8e6cb2a35f96f24634bf5b0db6617658e89ec3149c5faa911f1`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1100.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 63.72 | **67.77** | 59.2 / 67.7 / 76.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 61.97 | **63.06** | 56.4 / 62.7 / 70.8 | +0.0 MW | +0.0 MW |
| **SA1** | -9.13 | **-7.56** | -15.3 / -7.2 / -1.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-7.55** | -13.4 / -7.4 / -2.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -7.48 | **-6.23** | -12.7 / -5.9 / -1.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `558`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$177,322.29` vs AEMO Baseline `A$162,257.85` (**+15,064.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$173,152.23` vs AEMO Baseline `A$158,668.91` (**+14,483.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$4,054.76` vs AEMO Baseline `A$4,622.50` (**-567.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$168,812.74` (`379.5 MWh`) vs AEMO Baseline `A$155,067.69` (`384.5 MWh`) (**+13,745.05**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.24 | 9.51 | -7.1% |
| QLD1 | 9.82 | 7.84 | -20.2% |
| SA1 | 30.77 | 19.17 | -37.7% |
| TAS1 | 11.31 | 9.21 | -18.6% |
| VIC1 | 11.63 | 9.84 | -15.5% |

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
