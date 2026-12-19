# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T15:00:00+11:00`
- **Published (Sydney):** `2026-12-19T14:52:12.234733+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `cf7e1379ca9ffef1c6ac117156154767bfeff358cb8fc946f8be3693c0b99e4a`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1500.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 83.69 | **88.50** | 77.4 / 87.7 / 102.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 70.75 | **74.19** | 65.5 / 73.5 / 84.8 | +0.0 MW | +0.0 MW |
| **SA1** | -55.50 | **-72.41** | -102.9 / -68.6 / -53.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -26.92 | **-34.44** | -47.6 / -33.2 / -25.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -25.13 | **-30.71** | -39.9 / -29.7 / -24.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2808` (`v3`: 825 · `v4`: 1516 · `v5`: 467)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,265,818.29` vs AEMO Baseline `A$1,042,775.56` (**+223,042.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,245,607.83` vs AEMO Baseline `A$1,022,265.44` (**+223,342.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,369.09` vs AEMO Baseline `A$37,278.62` (**-4,909.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,268,875.15` (`352.5 MWh`) vs AEMO Baseline `A$1,050,233.47` (`359.3 MWh`) (**+218,641.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.99 | 11.23 | -29.8% |
| QLD1 | 13.88 | 10.18 | -26.7% |
| SA1 | 39.05 | 32.92 | -15.7% |
| TAS1 | 15.05 | 11.96 | -20.5% |
| VIC1 | 15.41 | 12.62 | -18.1% |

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
