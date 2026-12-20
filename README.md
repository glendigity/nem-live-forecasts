# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T15:00:00+11:00`
- **Published (Sydney):** `2026-12-20T14:53:00.212197+11:00` (**`+120s`** before interval start)
- **SHA-256 Digest:** `a601f056002689a4ceb7d375eb2f9cc2e642452dbb93bf5dbb6d10f4153c6c41`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1500.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 61.02 | **62.08** | 54.8 / 62.0 / 69.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 56.39 | **57.35** | 51.1 / 57.0 / 64.7 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **-4.34** | -10.6 / -4.1 / 0.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -336.58 | **-91.56** | -239.4 / -75.5 / 5.1 | -100.0 MW | +0.0 MW |
| **VIC1** | -314.51 | **-159.80** | -309.5 / -141.1 / -59.2 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3083` (`v3`: 825 · `v4`: 1516 · `v5`: 742)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,304,949.63` vs AEMO Baseline `A$1,078,811.01` (**+226,138.61**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,282,930.35` vs AEMO Baseline `A$1,056,555.49` (**+226,374.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,834.50` vs AEMO Baseline `A$38,991.34` (**-5,156.83**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,320,273.56` (`397.7 MWh`) vs AEMO Baseline `A$1,091,863.53` (`446.8 MWh`) (**+228,410.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.21 | 10.83 | -28.8% |
| QLD1 | 13.14 | 9.73 | -26.0% |
| SA1 | 36.10 | 30.49 | -15.5% |
| TAS1 | 14.61 | 11.52 | -21.1% |
| VIC1 | 15.13 | 12.21 | -19.3% |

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
