# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T10:50:00+11:00`
- **Published (Sydney):** `2026-12-18T10:42:28.421985+11:00` (**`+152s`** before interval start)
- **SHA-256 Digest:** `1cc50a04b24b5fc3a66cc801a50768077124c62aa5c36ca8ddffc5cb670ed416`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1050.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.24 | **95.69** | 81.9 / 93.8 / 115.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 72.50 | **77.61** | 68.4 / 76.4 / 90.8 | +0.0 MW | +0.0 MW |
| **SA1** | -78.01 | **-73.45** | -90.0 / -73.3 / -57.1 | -100.0 MW | -100.0 MW |
| **TAS1** | -47.25 | **-46.23** | -64.0 / -47.0 / -25.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-47.22** | -62.8 / -46.9 / -32.4 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2479` (`v3`: 825 · `v4`: 1516 · `v5`: 138)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,173,791.19` vs AEMO Baseline `A$954,960.55` (**+218,830.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,155,585.09` vs AEMO Baseline `A$936,498.64` (**+219,086.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,057.88` vs AEMO Baseline `A$34,944.45` (**-4,886.58**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,177,747.69` (`155.5 MWh`) vs AEMO Baseline `A$961,148.46` (`155.7 MWh`) (**+216,599.23**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.42 | 11.29 | -31.3% |
| QLD1 | 14.32 | 10.52 | -26.5% |
| SA1 | 42.95 | 36.14 | -15.9% |
| TAS1 | 15.58 | 12.04 | -22.7% |
| VIC1 | 15.82 | 12.71 | -19.7% |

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
