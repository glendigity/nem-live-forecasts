# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T01:20:00+11:00`
- **Published (Sydney):** `2026-12-18T01:12:09.177885+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `eb5212b6897321b938cd2a85374ae692b27bd1df5e6ecfc5c86018c3ce5c4349`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0120.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.81 | **129.09** | 119.6 / 128.8 / 139.7 | +0.0 MW | +100.0 MW |
| **QLD1** | 114.73 | **120.91** | 112.2 / 120.3 / 131.4 | +0.0 MW | +0.0 MW |
| **SA1** | 90.38 | **90.17** | 79.4 / 90.4 / 100.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 60.19 | **59.37** | 54.6 / 59.4 / 64.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **14.55** | 10.5 / 14.4 / 19.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2375` (`v3`: 825 · `v4`: 1516 · `v5`: 34)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,167,848.18` vs AEMO Baseline `A$934,635.82` (**+233,212.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,150,328.55` vs AEMO Baseline `A$916,757.24` (**+233,571.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,395.13` vs AEMO Baseline `A$34,185.23` (**-4,790.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,157,637.39` (`298.1 MWh`) vs AEMO Baseline `A$947,265.86` (`504.2 MWh`) (**+210,371.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.71 | 11.44 | -31.5% |
| QLD1 | 14.67 | 10.72 | -26.9% |
| SA1 | 44.28 | 37.26 | -15.9% |
| TAS1 | 15.75 | 12.14 | -23.0% |
| VIC1 | 15.98 | 12.83 | -19.7% |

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
