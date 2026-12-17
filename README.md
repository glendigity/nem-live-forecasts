# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T03:10:00+11:00`
- **Published (Sydney):** `2026-12-18T03:02:24.785412+11:00` (**`+156s`** before interval start)
- **SHA-256 Digest:** `153dfe3c01a99b16456f67643f124a1b6147af5eed8f5ff0d821b57ec370b7cf`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.45 | **106.42** | 99.7 / 106.5 / 113.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **107.66** | 101.0 / 107.4 / 115.1 | +0.0 MW | +0.0 MW |
| **SA1** | 73.89 | **73.57** | 64.2 / 73.9 / 81.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 46.83 | **47.26** | 42.5 / 47.1 / 52.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 7.06 | **13.77** | 6.6 / 12.7 / 24.1 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2399` (`v3`: 825 · `v4`: 1516 · `v5`: 58)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,172,730.67` vs AEMO Baseline `A$942,922.09` (**+229,808.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,155,084.38` vs AEMO Baseline `A$924,960.18` (**+230,124.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,566.53` vs AEMO Baseline `A$34,365.44` (**-4,798.91**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,158,399.97` (`227.6 MWh`) vs AEMO Baseline `A$948,557.97` (`413.8 MWh`) (**+209,842.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.73 | 11.44 | -31.6% |
| QLD1 | 14.62 | 10.72 | -26.7% |
| SA1 | 43.93 | 36.96 | -15.9% |
| TAS1 | 15.71 | 12.12 | -22.9% |
| VIC1 | 15.94 | 12.82 | -19.6% |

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
