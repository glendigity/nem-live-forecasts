# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T01:15:00+11:00`
- **Published (Sydney):** `2026-12-22T01:07:13.477773+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `e40fcd31db6a48c3ab50061653014e2c5f0245560c96fa3d136da36173757dda`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-0115.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 117.78 | **102.21** | 89.8 / 103.2 / 111.7 | +0.0 MW | +100.0 MW |
| **QLD1** | 101.49 | **95.06** | 85.5 / 95.7 / 102.6 | +0.0 MW | +0.0 MW |
| **SA1** | 91.71 | **102.36** | 80.3 / 101.8 / 125.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 47.16 | **52.47** | 44.0 / 51.8 / 62.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **21.83** | 10.7 / 20.7 / 35.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3488` (`v3`: 825 · `v4`: 1516 · `v5`: 1147)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,499,300.59` vs AEMO Baseline `A$1,235,101.37` (**+264,199.22**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,473,921.43` vs AEMO Baseline `A$1,209,947.14` (**+263,974.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,699.56` vs AEMO Baseline `A$44,696.55` (**-5,996.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,503,552.44` (`295.2 MWh`) vs AEMO Baseline `A$1,256,937.18` (`447.9 MWh`) (**+246,615.26**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.53 | 10.49 | -27.8% |
| QLD1 | 12.53 | 9.26 | -26.1% |
| SA1 | 34.40 | 28.33 | -17.7% |
| TAS1 | 16.35 | 12.56 | -23.2% |
| VIC1 | 17.80 | 13.17 | -26.0% |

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
