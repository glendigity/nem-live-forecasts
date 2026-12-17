# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T06:15:00+11:00`
- **Published (Sydney):** `2026-12-18T06:07:16.672072+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `2f0980356e2502e4afac346cc82369e99dfb95e9e2a896ce7ebe24d205e551a5`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0615.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 139.80 | **127.94** | 110.1 / 128.0 / 145.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 139.50 | **139.11** | 122.6 / 138.9 / 155.7 | +0.0 MW | +0.0 MW |
| **SA1** | 93.73 | **77.86** | 52.6 / 79.2 / 98.6 | +0.0 MW | +100.0 MW |
| **TAS1** | 73.15 | **54.97** | 26.0 / 57.2 / 76.6 | +100.0 MW | +100.0 MW |
| **VIC1** | 31.78 | **22.09** | 9.6 / 21.7 / 35.1 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2433` (`v3`: 825 · `v4`: 1516 · `v5`: 92)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,179,000.07` vs AEMO Baseline `A$948,944.79` (**+230,055.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,161,117.11` vs AEMO Baseline `A$930,766.22` (**+230,350.89**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,809.15` vs AEMO Baseline `A$34,653.05` (**-4,843.90**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,153,669.08` (`171.5 MWh`) vs AEMO Baseline `A$946,608.21` (`346.0 MWh`) (**+207,060.87**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.59 | 11.36 | -31.5% |
| QLD1 | 14.51 | 10.65 | -26.6% |
| SA1 | 43.46 | 36.57 | -15.9% |
| TAS1 | 15.73 | 12.14 | -22.8% |
| VIC1 | 15.99 | 12.84 | -19.7% |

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
