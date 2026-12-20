# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T13:15:00+11:00`
- **Published (Sydney):** `2026-12-20T13:07:32.495128+11:00` (**`+148s`** before interval start)
- **SHA-256 Digest:** `a4b0422369829d09b83b599197949d1908b2e6c64eccc45b739282b8eba763ab`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1315.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.11 | **53.98** | 46.7 / 54.0 / 61.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 47.54 | **47.56** | 41.1 / 47.5 / 54.1 | +0.0 MW | +0.0 MW |
| **SA1** | -3.82 | **-5.97** | -14.3 / -5.3 / -0.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -59.68 | **-20.71** | -62.7 / -18.5 / 16.6 | +100.0 MW | +0.0 MW |
| **VIC1** | -56.03 | **-29.04** | -53.6 / -29.1 / -4.0 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3066` (`v3`: 825 · `v4`: 1516 · `v5`: 725)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,518.52` vs AEMO Baseline `A$1,075,927.26` (**+227,591.26**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,582.57` vs AEMO Baseline `A$1,053,837.20` (**+227,745.37**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,777.05` vs AEMO Baseline `A$38,938.60` (**-5,161.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,746.94` (`320.9 MWh`) vs AEMO Baseline `A$1,089,933.32` (`361.1 MWh`) (**+228,813.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.28 | 10.88 | -28.8% |
| QLD1 | 13.19 | 9.77 | -25.9% |
| SA1 | 36.26 | 30.63 | -15.5% |
| TAS1 | 14.61 | 11.50 | -21.3% |
| VIC1 | 15.14 | 12.21 | -19.3% |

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
