# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T15:20:00+11:00`
- **Published (Sydney):** `2026-12-25T15:12:21.586383+11:00` (**`+159s`** before interval start)
- **SHA-256 Digest:** `2adb3b6287e03cfa0191d71f8e3f6101b3d4930f0342493df292f9565294cb8e`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1520.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.40 | **19.05** | 3.5 / 19.2 / 35.1 | +0.0 MW | +0.0 MW |
| **QLD1** | -7.85 | **-11.32** | -15.1 / -11.0 / -8.5 | +0.0 MW | +0.0 MW |
| **SA1** | -20.00 | **-20.80** | -27.0 / -20.3 / -16.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -58.91 | **-48.77** | -58.4 / -49.7 / -36.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -199.00 | **-47.85** | -84.5 / -45.7 / -23.2 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4478` (`v3`: 825 · `v4`: 1516 · `v5`: 2137)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,248.61` vs AEMO Baseline `A$1,596,232.98` (**+310,015.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,411.51` vs AEMO Baseline `A$1,564,382.49` (**+309,029.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,322.73` vs AEMO Baseline `A$53,449.07` (**-6,126.34**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,921,440.00` (`623.5 MWh`) vs AEMO Baseline `A$1,617,844.40` (`516.4 MWh`) (**+303,595.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.14 | 9.81 | -25.4% |
| QLD1 | 11.20 | 8.35 | -25.4% |
| SA1 | 30.90 | 25.64 | -17.0% |
| TAS1 | 19.45 | 13.74 | -29.3% |
| VIC1 | 24.86 | 17.81 | -28.4% |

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
