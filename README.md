# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T04:30:00+11:00`
- **Published (Sydney):** `2026-12-26T04:22:10.133950+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `3513f38cefc49b0c3bf0055efab26b4f0e7d5cab3e9951f5bb7b9f2c700a2fd8`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0430.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 96.90 | **88.99** | 79.0 / 89.4 / 97.8 | +100.0 MW | +0.0 MW |
| **QLD1** | 91.86 | **91.39** | 82.0 / 91.4 / 100.5 | +100.0 MW | +0.0 MW |
| **SA1** | 36.33 | **35.40** | 28.1 / 35.3 / 42.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 1.01 | **-0.62** | -4.7 / -0.7 / 3.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **-0.71** | -4.6 / -0.8 / 3.3 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4624` (`v3`: 825 · `v4`: 1516 · `v5`: 2283)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,914,089.13` vs AEMO Baseline `A$1,600,834.67` (**+313,254.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,880,768.71` vs AEMO Baseline `A$1,568,550.85` (**+312,217.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,106.65` vs AEMO Baseline `A$54,236.22` (**-6,129.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,938,313.08` (`768.1 MWh`) vs AEMO Baseline `A$1,630,379.60` (`681.8 MWh`) (**+307,933.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.00 | 9.71 | -25.3% |
| QLD1 | 11.02 | 8.22 | -25.4% |
| SA1 | 30.04 | 24.93 | -17.0% |
| TAS1 | 19.26 | 13.62 | -29.3% |
| VIC1 | 24.25 | 17.37 | -28.4% |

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
