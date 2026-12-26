# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T17:25:00+11:00`
- **Published (Sydney):** `2026-12-26T17:17:20.166748+11:00` (**`+160s`** before interval start)
- **SHA-256 Digest:** `f4e430ecd9303836a7efabb0843d43860ce4afb3434d727109674410d6942d32`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1725.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 39.01 | **52.26** | 32.0 / 51.3 / 76.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 30.95 | **37.31** | 20.7 / 36.2 / 57.7 | -100.0 MW | +0.0 MW |
| **SA1** | -9.15 | **-9.98** | -17.4 / -10.1 / -2.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.08 | **29.42** | 0.1 / 27.9 / 66.0 | +0.0 MW | +100.0 MW |
| **VIC1** | -0.56 | **-0.44** | -5.5 / -0.6 / 5.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4757` (`v3`: 825 · `v4`: 1516 · `v5`: 2416)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,936,887.72` vs AEMO Baseline `A$1,615,476.61` (**+321,411.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,902,459.13` vs AEMO Baseline `A$1,582,378.57` (**+320,080.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,732.93` vs AEMO Baseline `A$54,916.08` (**-6,183.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,951,192.06` (`842.9 MWh`) vs AEMO Baseline `A$1,637,294.65` (`746.9 MWh`) (**+313,897.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.78 | 9.56 | -25.1% |
| QLD1 | 10.80 | 8.07 | -25.3% |
| SA1 | 29.30 | 24.33 | -17.0% |
| TAS1 | 19.74 | 13.54 | -31.4% |
| VIC1 | 23.69 | 16.99 | -28.3% |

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
