# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T02:00:00+11:00`
- **Published (Sydney):** `2026-12-29T01:52:08.440261+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `a42f9f9bd1315ee92e1cb88db0d71376e4a36d2a7db0690d91a3ebb55702f344`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0200.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 133.37 | **124.31** | 112.7 / 125.1 / 133.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 124.83 | **126.86** | 117.3 / 126.8 / 136.5 | +0.0 MW | +0.0 MW |
| **SA1** | -3.05 | **8.05** | -13.0 / 5.1 / 38.8 | +0.0 MW | -100.0 MW |
| **TAS1** | 102.17 | **121.76** | 101.6 / 120.2 / 147.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 110.25 | **169.22** | 122.0 / 165.1 / 226.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5404` (`v3`: 825 · `v4`: 1516 · `v5`: 3063)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,190,478.31` vs AEMO Baseline `A$1,802,059.00` (**+388,419.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150,810.53` vs AEMO Baseline `A$1,764,836.02` (**+385,974.52**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,060.97` vs AEMO Baseline `A$59,317.01` (**-7,256.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,135,365.48` (`10.2 MWh`) vs AEMO Baseline `A$1,775,865.69` (`142.4 MWh`) (**+359,499.80**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.32 | 9.34 | -24.1% |
| QLD1 | 10.51 | 7.93 | -24.5% |
| SA1 | 28.00 | 22.54 | -19.5% |
| TAS1 | 18.57 | 12.93 | -30.4% |
| VIC1 | 22.03 | 15.86 | -28.0% |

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
