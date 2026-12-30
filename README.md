# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T04:05:00+11:00`
- **Published (Sydney):** `2026-12-31T03:57:28.284450+11:00` (**`+152s`** before interval start)
- **SHA-256 Digest:** `385151b19e16af864579a48101910d6b0ab827785035979b07f41fef26d6451c`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0405.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.88 | **112.91** | 101.7 / 112.1 / 127.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 91.51 | **101.15** | 92.0 / 100.3 / 112.9 | +0.0 MW | +0.0 MW |
| **SA1** | 101.61 | **116.01** | 97.6 / 114.4 / 140.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 94.73 | **104.79** | 91.0 / 103.8 / 121.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 99.73 | **109.68** | 96.7 / 108.6 / 126.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5972` (`v3`: 825 · `v4`: 1516 · `v5`: 3631)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,391,255.62` vs AEMO Baseline `A$1,968,864.08` (**+422,391.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,346,842.92` vs AEMO Baseline `A$1,927,509.65` (**+419,333.27**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,188.89` vs AEMO Baseline `A$68,994.09` (**-8,805.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,892.34` (`410.0 MWh`) vs AEMO Baseline `A$2,005,219.22` (`583.9 MWh`) (**+393,673.12**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.08 | 9.28 | -23.2% |
| QLD1 | 11.01 | 8.18 | -25.7% |
| SA1 | 26.86 | 21.72 | -19.1% |
| TAS1 | 19.84 | 13.62 | -31.4% |
| VIC1 | 23.20 | 16.67 | -28.2% |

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
