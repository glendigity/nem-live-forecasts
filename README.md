# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T03:30:00+11:00`
- **Published (Sydney):** `2026-12-20T03:22:41.409398+11:00` (**`+139s`** before interval start)
- **SHA-256 Digest:** `0c6e476e670d362ab1673bae3a1262d53e02ac9eda9090970e814d3b3faa72ff`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0330.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.93 | **78.22** | 71.3 / 78.6 / 84.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 73.65 | **72.43** | 66.8 / 72.5 / 77.7 | +0.0 MW | +0.0 MW |
| **SA1** | 65.35 | **64.57** | 56.5 / 64.8 / 71.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 69.02 | **67.72** | 60.9 / 68.1 / 73.1 | -100.0 MW | +0.0 MW |
| **VIC1** | 56.01 | **60.93** | 50.5 / 60.8 / 71.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2955` (`v3`: 825 · `v4`: 1516 · `v5`: 614)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,296,436.72` vs AEMO Baseline `A$1,054,058.84` (**+242,377.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,275,169.33` vs AEMO Baseline `A$1,032,643.78` (**+242,525.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,074.37` vs AEMO Baseline `A$38,162.64` (**-5,088.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,290,915.43` (`260.1 MWh`) vs AEMO Baseline `A$1,077,168.60` (`591.6 MWh`) (**+213,746.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.58 | 11.02 | -29.3% |
| QLD1 | 13.46 | 9.95 | -26.1% |
| SA1 | 37.46 | 31.58 | -15.7% |
| TAS1 | 14.76 | 11.73 | -20.5% |
| VIC1 | 15.24 | 12.41 | -18.5% |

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
