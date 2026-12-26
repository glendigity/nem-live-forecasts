# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T21:40:00+11:00`
- **Published (Sydney):** `2026-12-26T21:32:12.821777+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `c29c473d5e146d28fb06b319a30746bf843b79d1426f257aef01387d47caaac8`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-2140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.40 | **103.80** | 92.0 / 104.6 / 113.5 | +100.0 MW | +100.0 MW |
| **QLD1** | 100.73 | **98.86** | 89.4 / 98.9 / 107.9 | +0.0 MW | +0.0 MW |
| **SA1** | 95.36 | **89.28** | 77.5 / 89.7 / 99.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 88.39 | **82.77** | 70.6 / 83.6 / 92.2 | +0.0 MW | +100.0 MW |
| **VIC1** | 70.22 | **71.43** | 61.9 / 71.2 / 81.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4803` (`v3`: 825 · `v4`: 1516 · `v5`: 2462)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,938,966.54` vs AEMO Baseline `A$1,619,980.81` (**+318,985.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,904,167.36` vs AEMO Baseline `A$1,586,466.10` (**+317,701.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,064.37` vs AEMO Baseline `A$55,242.81` (**-6,178.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,993,479.04` (`967.2 MWh`) vs AEMO Baseline `A$1,671,130.55` (`830.0 MWh`) (**+322,348.49**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.81 | 9.59 | -25.1% |
| QLD1 | 10.83 | 8.10 | -25.2% |
| SA1 | 29.14 | 24.19 | -17.0% |
| TAS1 | 19.74 | 13.54 | -31.4% |
| VIC1 | 23.59 | 16.93 | -28.2% |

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
