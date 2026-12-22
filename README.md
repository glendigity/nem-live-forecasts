# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T01:15:00+11:00`
- **Published (Sydney):** `2026-12-23T01:07:34.672553+11:00` (**`+146s`** before interval start)
- **SHA-256 Digest:** `bb55ceea72c31954e8526e1ef821f3af76eb4c2456ce56fec89fd37d1a5aaf50`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0115.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 140.38 | **127.62** | 114.1 / 127.8 / 140.8 | +0.0 MW | +100.0 MW |
| **QLD1** | 128.08 | **126.88** | 115.1 / 126.5 / 139.4 | +100.0 MW | +100.0 MW |
| **SA1** | 115.79 | **109.68** | 94.3 / 110.4 / 122.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 119.84 | **111.20** | 97.5 / 111.8 / 122.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 128.91 | **122.81** | 108.3 / 122.7 / 137.4 | +45.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3762` (`v3`: 825 · `v4`: 1516 · `v5`: 1421)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,832,546.37` vs AEMO Baseline `A$1,536,449.58` (**+296,096.79**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,803,786.08` vs AEMO Baseline `A$1,507,870.01` (**+295,916.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,064.10` vs AEMO Baseline `A$49,094.70` (**-6,030.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,799,871.42` (`42.5 MWh`) vs AEMO Baseline `A$1,518,634.51` (`125.7 MWh`) (**+281,236.91**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.94 | 10.12 | -27.4% |
| QLD1 | 11.96 | 8.87 | -25.8% |
| SA1 | 35.36 | 29.09 | -17.7% |
| TAS1 | 17.94 | 14.05 | -21.7% |
| VIC1 | 27.48 | 19.55 | -28.9% |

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
