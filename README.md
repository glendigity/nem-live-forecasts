# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T06:40:00+11:00`
- **Published (Sydney):** `2026-12-19T06:32:08.340961+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `a0079039487bd6a872006be7e78d46a0ac38431cb774d8e4a07522710d9682f2`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0640.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 114.56 | **102.25** | 89.7 / 103.0 / 112.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 93.83 | **91.32** | 82.2 / 91.6 / 99.4 | +0.0 MW | +0.0 MW |
| **SA1** | 84.45 | **74.06** | 51.7 / 76.0 / 89.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.24 | **66.52** | 48.7 / 68.5 / 77.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 62.15 | **57.30** | 44.0 / 58.0 / 67.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2718` (`v3`: 825 · `v4`: 1516 · `v5`: 377)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,244,653.87` vs AEMO Baseline `A$1,020,533.37` (**+224,120.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,224,943.41` vs AEMO Baseline `A$1,000,605.98` (**+224,337.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,550.47` vs AEMO Baseline `A$36,536.97` (**-4,986.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,219,483.64` (`42.0 MWh`) vs AEMO Baseline `A$1,001,476.92` (`54.9 MWh`) (**+218,006.72**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.15 | 11.20 | -30.6% |
| QLD1 | 14.12 | 10.32 | -26.9% |
| SA1 | 40.02 | 33.64 | -15.9% |
| TAS1 | 15.21 | 11.92 | -21.6% |
| VIC1 | 15.57 | 12.59 | -19.2% |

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
