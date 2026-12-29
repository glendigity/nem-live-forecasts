# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T15:55:00+11:00`
- **Published (Sydney):** `2026-12-29T15:47:08.089323+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `1d0624fa6693a1097c71fd5eded35fd95f1f5726ac62d7d9f41657f1f7206457`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1555.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.67 | **90.30** | 75.9 / 89.8 / 106.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 79.75 | **102.55** | 83.5 / 100.4 / 128.3 | +0.0 MW | -100.0 MW |
| **SA1** | -20.00 | **-20.28** | -29.9 / -19.9 / -12.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 89.37 | **43.73** | 7.4 / 43.0 / 84.7 | +0.0 MW | +100.0 MW |
| **VIC1** | 298.93 | **87.94** | 15.1 / 79.8 / 204.8 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5564` (`v3`: 825 · `v4`: 1516 · `v5`: 3223)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,216,813.19` vs AEMO Baseline `A$1,843,410.38` (**+373,402.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,175,841.84` vs AEMO Baseline `A$1,804,871.49` (**+370,970.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$53,883.56` vs AEMO Baseline `A$61,410.01` (**-7,526.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,227,999.71` (`510.9 MWh`) vs AEMO Baseline `A$1,859,920.28` (`549.1 MWh`) (**+368,079.43**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.17 | 9.26 | -23.9% |
| QLD1 | 10.44 | 7.89 | -24.5% |
| SA1 | 27.82 | 22.48 | -19.2% |
| TAS1 | 19.25 | 13.31 | -30.8% |
| VIC1 | 22.73 | 16.28 | -28.4% |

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
