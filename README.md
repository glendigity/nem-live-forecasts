# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T07:15:00+11:00`
- **Published (Sydney):** `2026-12-27T07:07:10.984393+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `a53e32595cbce8858cf432f2c11c698d52ea852c2bd97b910f3319f5d6108fb4`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-0715.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.12 | **47.31** | 27.7 / 48.5 / 64.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 55.53 | **7.00** | -10.0 / 6.7 / 26.6 | +0.0 MW | +100.0 MW |
| **SA1** | 83.56 | **68.17** | 45.3 / 69.0 / 88.5 | +0.0 MW | +100.0 MW |
| **TAS1** | 81.85 | **69.10** | 52.7 / 70.6 / 80.7 | +0.0 MW | +100.0 MW |
| **VIC1** | 80.33 | **64.04** | 48.1 / 64.8 / 77.7 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4917` (`v3`: 825 · `v4`: 1516 · `v5`: 2576)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,018,489.78` vs AEMO Baseline `A$1,665,900.13` (**+352,589.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,982,800.99` vs AEMO Baseline `A$1,631,893.75` (**+350,907.23**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,361.28` vs AEMO Baseline `A$55,590.91` (**-6,229.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,991,965.96` (`19.0 MWh`) vs AEMO Baseline `A$1,670,340.52` (`296.7 MWh`) (**+321,625.45**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.64 | 9.49 | -24.9% |
| QLD1 | 10.71 | 8.01 | -25.2% |
| SA1 | 28.68 | 23.80 | -17.0% |
| TAS1 | 19.38 | 13.32 | -31.2% |
| VIC1 | 23.19 | 16.65 | -28.2% |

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
