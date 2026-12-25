# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T07:10:00+11:00`
- **Published (Sydney):** `2026-12-26T07:02:56.266990+11:00` (**`+124s`** before interval start)
- **SHA-256 Digest:** `30c2da54e5fb82e75ebfa37d371767782439dfc7aed729deafc7905220c49973`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0710.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 59.71 | **27.48** | 8.5 / 28.0 / 46.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 55.53 | **23.08** | 7.1 / 23.5 / 38.5 | +0.0 MW | +100.0 MW |
| **SA1** | 22.60 | **12.70** | 0.6 / 13.0 / 23.8 | +100.0 MW | +100.0 MW |
| **TAS1** | 73.12 | **39.07** | 13.3 / 38.7 / 67.0 | +0.0 MW | +100.0 MW |
| **VIC1** | -0.56 | **-4.08** | -9.9 / -3.9 / 1.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4660` (`v3`: 825 · `v4`: 1516 · `v5`: 2319)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,931,030.36` vs AEMO Baseline `A$1,610,016.85` (**+321,013.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,897,318.87` vs AEMO Baseline `A$1,577,408.02` (**+319,910.85**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,206.39` vs AEMO Baseline `A$54,333.17` (**-6,126.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,940,464.56` (`427.6 MWh`) vs AEMO Baseline `A$1,629,752.60` (`479.8 MWh`) (**+310,711.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.96 | 9.67 | -25.4% |
| QLD1 | 10.99 | 8.20 | -25.4% |
| SA1 | 29.83 | 24.76 | -17.0% |
| TAS1 | 19.25 | 13.56 | -29.6% |
| VIC1 | 24.08 | 17.25 | -28.4% |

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
