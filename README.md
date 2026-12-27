# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T18:30:00+11:00`
- **Published (Sydney):** `2026-12-27T18:22:09.733059+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `95e01e80367a3afe5b65c519f706bf6b9d87f9e79445c75bd96f6e02c89b19b6`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-1830.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.51 | **101.29** | 89.6 / 102.0 / 111.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 100.03 | **107.45** | 97.0 / 107.0 / 119.4 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **10.79** | -13.8 / 3.7 / 58.8 | +0.0 MW | -100.0 MW |
| **TAS1** | 27.60 | **39.14** | 21.1 / 34.6 / 72.3 | -100.0 MW | +0.0 MW |
| **VIC1** | 26.07 | **38.74** | 21.1 / 35.7 / 66.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5043` (`v3`: 825 · `v4`: 1516 · `v5`: 2702)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,025,427.44` vs AEMO Baseline `A$1,680,020.35` (**+345,407.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,988,388.23` vs AEMO Baseline `A$1,644,682.44` (**+343,705.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,383.95` vs AEMO Baseline `A$56,861.38` (**-6,477.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,059,279.67` (`980.6 MWh`) vs AEMO Baseline `A$1,717,148.23` (`929.5 MWh`) (**+342,131.45**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.60 | 9.49 | -24.7% |
| QLD1 | 10.69 | 8.01 | -25.1% |
| SA1 | 28.14 | 23.35 | -17.0% |
| TAS1 | 19.14 | 13.28 | -30.7% |
| VIC1 | 22.79 | 16.42 | -28.0% |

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
