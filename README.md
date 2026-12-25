# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T17:20:00+11:00`
- **Published (Sydney):** `2026-12-25T17:12:11.712189+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `25f597026718f71d71695f6d88c786337b32197890a592fb952a4006077459e4`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1720.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 2.90 | **16.59** | 6.5 / 14.4 / 33.3 | +0.0 MW | -100.0 MW |
| **QLD1** | -4.51 | **-4.09** | -8.3 / -4.5 / 1.8 | -100.0 MW | -100.0 MW |
| **SA1** | -9.13 | **-11.84** | -18.7 / -11.1 / -7.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -6.49 | **-46.69** | -82.1 / -46.5 / -10.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -63.60 | **-61.20** | -68.1 / -61.3 / -54.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4501` (`v3`: 825 · `v4`: 1516 · `v5`: 2160)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,606.61` vs AEMO Baseline `A$1,596,407.65` (**+310,198.96**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,702.85` vs AEMO Baseline `A$1,564,523.83` (**+309,179.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,523.43` vs AEMO Baseline `A$53,649.86` (**-6,126.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,924,342.49` (`685.0 MWh`) vs AEMO Baseline `A$1,618,597.35` (`547.1 MWh`) (**+305,745.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.14 | 9.84 | -25.2% |
| QLD1 | 11.15 | 8.32 | -25.4% |
| SA1 | 30.76 | 25.53 | -17.0% |
| TAS1 | 19.39 | 13.73 | -29.2% |
| VIC1 | 24.81 | 17.76 | -28.4% |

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
