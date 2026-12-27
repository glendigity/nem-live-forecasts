# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T20:10:00+11:00`
- **Published (Sydney):** `2026-12-27T20:02:12.859007+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `70d371689a40af17e2f2a96cfd6c8bc9360505c780a90013708049be70f6a2f1`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-2010.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 119.32 | **113.68** | 104.8 / 113.9 / 122.2 | +100.0 MW | +100.0 MW |
| **QLD1** | 110.26 | **120.64** | 109.6 / 119.7 / 134.5 | +100.0 MW | +0.0 MW |
| **SA1** | 108.49 | **110.15** | 98.7 / 109.8 / 123.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 103.42 | **102.40** | 93.4 / 102.5 / 111.0 | +100.0 MW | +0.0 MW |
| **VIC1** | 110.56 | **110.85** | 100.8 / 110.6 / 121.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5061` (`v3`: 825 · `v4`: 1516 · `v5`: 2720)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,028,383.65` vs AEMO Baseline `A$1,683,651.89` (**+344,731.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,991,233.17` vs AEMO Baseline `A$1,648,255.38` (**+342,977.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,508.28` vs AEMO Baseline `A$56,983.48` (**-6,475.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,085,899.88` (`949.4 MWh`) vs AEMO Baseline `A$1,741,109.69` (`866.4 MWh`) (**+344,790.19**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.57 | 9.47 | -24.7% |
| QLD1 | 10.67 | 8.00 | -25.0% |
| SA1 | 28.09 | 23.33 | -17.0% |
| TAS1 | 19.13 | 13.28 | -30.6% |
| VIC1 | 22.75 | 16.41 | -27.9% |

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
