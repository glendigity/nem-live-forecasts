# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T00:05:00+11:00`
- **Published (Sydney):** `2026-12-22T23:57:13.635138+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `5e091a0e5e6eda7349bbcb4e94d813bd24220c77c86ded45dfbf38b8d33a6fcf`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0005.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 112.16 | **107.51** | 98.8 / 107.5 / 116.2 | +0.0 MW | +100.0 MW |
| **QLD1** | 102.98 | **105.11** | 97.5 / 104.8 / 113.4 | +0.0 MW | +0.0 MW |
| **SA1** | 87.83 | **82.81** | 69.2 / 83.3 / 94.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 160.01 | **101.65** | 77.9 / 103.2 / 121.0 | +100.0 MW | +100.0 MW |
| **VIC1** | 96.20 | **93.16** | 82.2 / 93.2 / 103.6 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3744` (`v3`: 825 · `v4`: 1516 · `v5`: 1403)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,817,372.22` vs AEMO Baseline `A$1,518,572.60` (**+298,799.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,788,749.65` vs AEMO Baseline `A$1,490,158.45` (**+298,591.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,919.17` vs AEMO Baseline `A$48,934.48` (**-6,015.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,802,341.77` (`191.9 MWh`) vs AEMO Baseline `A$1,520,420.82` (`305.1 MWh`) (**+281,920.95**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.99 | 10.14 | -27.5% |
| QLD1 | 11.99 | 8.89 | -25.8% |
| SA1 | 35.48 | 29.17 | -17.8% |
| TAS1 | 18.01 | 14.07 | -21.9% |
| VIC1 | 27.59 | 19.61 | -28.9% |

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
