# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T17:10:00+11:00`
- **Published (Sydney):** `2026-12-18T17:02:14.106601+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `f175b257cd46e45995a2af5493e7f47276a28337e02c85c3c57247d8fdff43e9`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1710.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.52 | **124.28** | 103.6 / 124.1 / 145.5 | +100.0 MW | +0.0 MW |
| **QLD1** | 108.36 | **138.11** | 113.8 / 136.8 / 166.0 | +0.0 MW | -100.0 MW |
| **SA1** | -7.10 | **-9.03** | -16.2 / -8.3 / -4.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -47.11 | **-32.90** | -46.9 / -34.3 / -14.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-31.79** | -47.2 / -31.6 / -17.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2560` (`v3`: 825 · `v4`: 1516 · `v5`: 219)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,196,841.94` vs AEMO Baseline `A$976,203.66` (**+220,638.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,178,057.51` vs AEMO Baseline `A$957,103.15` (**+220,954.36**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,993.64` vs AEMO Baseline `A$35,826.10` (**-4,832.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,200,596.65` (`531.5 MWh`) vs AEMO Baseline `A$979,853.32` (`567.2 MWh`) (**+220,743.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.41 | 11.42 | -30.4% |
| QLD1 | 14.57 | 10.63 | -27.0% |
| SA1 | 41.82 | 35.24 | -15.7% |
| TAS1 | 15.55 | 12.14 | -21.9% |
| VIC1 | 15.57 | 12.63 | -18.9% |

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
