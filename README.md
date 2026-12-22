# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T00:10:00+11:00`
- **Published (Sydney):** `2026-12-23T00:02:12.195489+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `33ff580f0503b2d6f5151a490c9efe24b3d22269424cf2d22f3c4558ed10c7cb`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0010.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **110.77** | 100.3 / 111.1 / 120.4 | +100.0 MW | +0.0 MW |
| **QLD1** | 106.73 | **106.91** | 98.7 / 106.8 / 115.2 | +0.0 MW | +0.0 MW |
| **SA1** | 94.61 | **88.35** | 73.0 / 89.3 / 100.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 97.08 | **107.19** | 93.1 / 105.4 / 126.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 104.42 | **99.38** | 87.0 / 99.7 / 110.5 | +100.0 MW | +0.0 MW |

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
