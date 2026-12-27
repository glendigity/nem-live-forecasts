# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T07:10:00+11:00`
- **Published (Sydney):** `2026-12-28T07:02:11.821924+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `537ef1d2ce83f2f5ac2ba3ef1cf49a2b5252ac5cd48c440f1e91f342c4ad5ff7`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0710.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 85.99 | **67.58** | 55.0 / 68.6 / 77.5 | +0.0 MW | +100.0 MW |
| **QLD1** | 76.00 | **63.62** | 50.4 / 64.4 / 74.6 | +0.0 MW | +100.0 MW |
| **SA1** | 86.84 | **74.70** | 55.1 / 75.5 / 91.9 | +0.0 MW | +100.0 MW |
| **TAS1** | 85.68 | **80.23** | 70.7 / 80.9 / 87.5 | +0.0 MW | +100.0 MW |
| **VIC1** | 84.31 | **69.36** | 53.8 / 70.4 / 81.7 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5194` (`v3`: 825 · `v4`: 1516 · `v5`: 2853)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,124,392.09` vs AEMO Baseline `A$1,744,077.37` (**+380,314.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,086,368.25` vs AEMO Baseline `A$1,708,139.19` (**+378,229.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,968.03` vs AEMO Baseline `A$58,063.30` (**-7,095.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,102,587.52` (`35.5 MWh`) vs AEMO Baseline `A$1,750,738.93` (`295.6 MWh`) (**+351,848.59**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.48 | 9.39 | -24.8% |
| QLD1 | 10.55 | 7.92 | -24.9% |
| SA1 | 27.76 | 22.96 | -17.3% |
| TAS1 | 18.89 | 13.10 | -30.6% |
| VIC1 | 22.50 | 16.18 | -28.1% |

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
