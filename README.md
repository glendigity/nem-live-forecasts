# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T07:05:00+11:00`
- **Published (Sydney):** `2026-12-22T06:57:15.768267+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `d7ebc7cfd87b309b3ff9179b70680bb7f36e77fa172744181a10170830c5ebd2`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-0705.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.58 | **69.40** | 56.4 / 70.4 / 79.3 | +0.0 MW | +100.0 MW |
| **QLD1** | 75.83 | **66.96** | 54.5 / 67.7 / 76.9 | +0.0 MW | +100.0 MW |
| **SA1** | 33.17 | **15.07** | -9.5 / 15.3 / 38.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 6.40 | **21.71** | 6.2 / 17.2 / 51.0 | +0.0 MW | -100.0 MW |
| **VIC1** | 6.01 | **17.35** | 7.3 / 15.7 / 31.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3551` (`v3`: 825 · `v4`: 1516 · `v5`: 1210)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,510,628.84` vs AEMO Baseline `A$1,256,288.90` (**+254,339.95**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,484,933.43` vs AEMO Baseline `A$1,230,651.95` (**+254,281.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,822.64` vs AEMO Baseline `A$44,822.69` (**-6,000.05**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,513,215.41` (`269.8 MWh`) vs AEMO Baseline `A$1,263,451.30` (`258.8 MWh`) (**+249,764.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.41 | 10.35 | -28.2% |
| QLD1 | 12.34 | 9.13 | -26.0% |
| SA1 | 33.90 | 27.93 | -17.6% |
| TAS1 | 16.24 | 12.47 | -23.2% |
| VIC1 | 17.71 | 13.06 | -26.2% |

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
