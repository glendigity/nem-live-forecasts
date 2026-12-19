# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T03:05:00+11:00`
- **Published (Sydney):** `2026-12-20T02:57:11.386343+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `418c9c7e97c0858701739ad5bd4e229e159cf44caf3d90a010fa9732d9557d30`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.93 | **78.80** | 72.5 / 79.1 / 84.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 74.59 | **74.36** | 68.8 / 74.4 / 79.7 | +0.0 MW | +0.0 MW |
| **SA1** | 64.94 | **64.09** | 56.4 / 64.2 / 71.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 68.78 | **68.16** | 61.4 / 68.3 / 74.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 56.01 | **58.33** | 49.2 / 57.9 / 68.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2949` (`v3`: 825 · `v4`: 1516 · `v5`: 608)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,294,316.10` vs AEMO Baseline `A$1,053,506.37` (**+240,809.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,273,080.80` vs AEMO Baseline `A$1,032,099.64` (**+240,981.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,042.06` vs AEMO Baseline `A$38,123.34` (**-5,081.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,291,948.76` (`294.9 MWh`) vs AEMO Baseline `A$1,077,069.46` (`600.7 MWh`) (**+214,879.30**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.61 | 11.03 | -29.3% |
| QLD1 | 13.48 | 9.96 | -26.1% |
| SA1 | 37.52 | 31.63 | -15.7% |
| TAS1 | 14.78 | 11.74 | -20.5% |
| VIC1 | 15.24 | 12.42 | -18.5% |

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
