# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T09:30:00+11:00`
- **Published (Sydney):** `2026-12-20T09:22:12.602906+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `a4398fc8eadd4c7ac91f30fc51c02f3e2fb9ba7910817ae62c7d0fcca2617821`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0930.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 34.94 | **40.76** | 32.6 / 40.2 / 50.7 | -100.0 MW | +0.0 MW |
| **QLD1** | 31.28 | **33.30** | 24.1 / 33.0 / 43.5 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-8.49** | -17.8 / -7.7 / -2.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -19.89 | **-17.86** | -29.4 / -18.1 / -5.1 | +0.0 MW | -100.0 MW |
| **VIC1** | -18.62 | **-17.74** | -26.8 / -17.7 / -8.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3021` (`v3`: 825 · `v4`: 1516 · `v5`: 680)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,304,253.37` vs AEMO Baseline `A$1,074,093.69` (**+230,159.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,282,425.76` vs AEMO Baseline `A$1,052,161.96` (**+230,263.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,559.46` vs AEMO Baseline `A$38,717.11` (**-5,157.65**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,317,262.88` (`271.2 MWh`) vs AEMO Baseline `A$1,088,912.14` (`282.0 MWh`) (**+228,350.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.43 | 10.94 | -29.1% |
| QLD1 | 13.32 | 9.86 | -26.0% |
| SA1 | 36.78 | 31.03 | -15.6% |
| TAS1 | 14.59 | 11.60 | -20.5% |
| VIC1 | 15.13 | 12.28 | -18.8% |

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
