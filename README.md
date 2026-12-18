# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T01:25:00+11:00`
- **Published (Sydney):** `2026-12-19T01:17:27.923147+11:00` (**`+153s`** before interval start)
- **SHA-256 Digest:** `1b070bef56e73bfa41a0f41be8a93ff71e95bccd4c220a8df7e213f57491f325`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 135.71 | **124.22** | 111.4 / 124.8 / 135.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 114.73 | **113.66** | 104.6 / 113.7 / 122.4 | +0.0 MW | +0.0 MW |
| **SA1** | 113.21 | **106.13** | 88.6 / 107.0 / 120.3 | +0.0 MW | +100.0 MW |
| **TAS1** | 115.90 | **106.58** | 90.1 / 108.2 / 117.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 115.10 | **103.58** | 85.3 / 104.8 / 117.7 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2655` (`v3`: 825 · `v4`: 1516 · `v5`: 314)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,236,891.48` vs AEMO Baseline `A$1,000,264.55` (**+236,626.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,217,369.57` vs AEMO Baseline `A$980,572.38` (**+236,797.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,400.79` vs AEMO Baseline `A$36,308.98` (**-4,908.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,213,320.59` (`129.5 MWh`) vs AEMO Baseline `A$998,041.24` (`310.1 MWh`) (**+215,279.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.31 | 11.37 | -30.3% |
| QLD1 | 14.37 | 10.49 | -27.0% |
| SA1 | 40.71 | 34.20 | -16.0% |
| TAS1 | 15.41 | 12.02 | -22.0% |
| VIC1 | 15.51 | 12.53 | -19.2% |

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
