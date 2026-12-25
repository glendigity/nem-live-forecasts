# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T07:05:00+11:00`
- **Published (Sydney):** `2026-12-26T06:57:13.610877+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `f280a5673ed5494dade73e8cb60a4d45e4f3e49d68ca395ad155164c625d12e0`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0705.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 58.58 | **29.57** | 11.1 / 29.8 / 48.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 55.53 | **24.93** | 9.4 / 25.1 / 40.5 | +0.0 MW | +100.0 MW |
| **SA1** | 22.11 | **13.35** | 1.3 / 13.5 / 24.9 | +100.0 MW | +100.0 MW |
| **TAS1** | 73.12 | **16.71** | -6.8 / 15.5 / 45.7 | +0.0 MW | +100.0 MW |
| **VIC1** | -0.56 | **-3.65** | -9.3 / -3.5 / 1.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4654` (`v3`: 825 · `v4`: 1516 · `v5`: 2313)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,929,355.74` vs AEMO Baseline `A$1,609,481.33` (**+319,874.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,895,710.32` vs AEMO Baseline `A$1,576,914.18` (**+318,796.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,189.67` vs AEMO Baseline `A$54,316.35` (**-6,126.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,935,443.64` (`499.2 MWh`) vs AEMO Baseline `A$1,627,822.05` (`525.0 MWh`) (**+307,621.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.96 | 9.68 | -25.3% |
| QLD1 | 10.99 | 8.20 | -25.4% |
| SA1 | 29.87 | 24.79 | -17.0% |
| TAS1 | 19.23 | 13.56 | -29.5% |
| VIC1 | 24.11 | 17.27 | -28.4% |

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
