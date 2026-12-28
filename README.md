# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T01:10:00+11:00`
- **Published (Sydney):** `2026-12-29T01:02:08.920758+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `98156354452ffdb2cd85fd2e82dae99ab2568ad2732f3161e25ed641e0bb43d5`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 140.38 | **131.54** | 121.5 / 131.9 / 140.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 124.86 | **128.16** | 119.5 / 127.7 / 138.1 | +0.0 MW | +0.0 MW |
| **SA1** | 147.59 | **140.73** | 122.4 / 141.5 / 156.2 | +100.0 MW | +100.0 MW |
| **TAS1** | 110.18 | **107.12** | 98.6 / 107.5 / 114.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 147.95 | **139.82** | 126.4 / 140.2 / 151.7 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5398` (`v3`: 825 · `v4`: 1516 · `v5`: 3057)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,183,381.57` vs AEMO Baseline `A$1,792,155.89` (**+391,225.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,143,769.44` vs AEMO Baseline `A$1,755,007.91` (**+388,761.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,047.56` vs AEMO Baseline `A$59,299.46` (**-7,251.90**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,145,857.42` (`70.5 MWh`) vs AEMO Baseline `A$1,781,885.39` (`223.8 MWh`) (**+363,972.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.32 | 9.35 | -24.2% |
| QLD1 | 10.52 | 7.94 | -24.5% |
| SA1 | 28.03 | 22.56 | -19.5% |
| TAS1 | 18.58 | 12.93 | -30.4% |
| VIC1 | 22.04 | 15.86 | -28.1% |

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
