# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T07:00:00+11:00`
- **Published (Sydney):** `2026-12-21T06:52:13.457311+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `4f5374ebf3a5bc467e0ddde04b10959118dd867e6685e9f2177eb048f2276c37`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0700.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.12 | **71.06** | 62.3 / 71.4 / 78.9 | +0.0 MW | +100.0 MW |
| **QLD1** | 67.73 | **62.48** | 53.7 / 62.7 / 70.4 | +0.0 MW | +0.0 MW |
| **SA1** | 73.60 | **64.72** | 51.4 / 65.5 / 75.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.20 | **69.03** | 59.6 / 69.7 / 76.1 | +100.0 MW | +100.0 MW |
| **VIC1** | 74.66 | **65.63** | 54.5 / 66.3 / 74.5 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3271` (`v3`: 825 · `v4`: 1516 · `v5`: 930)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,383,408.93` vs AEMO Baseline `A$1,121,008.34` (**+262,400.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,359,993.34` vs AEMO Baseline `A$1,097,724.12` (**+262,269.22**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,913.98` vs AEMO Baseline `A$42,690.24` (**-5,776.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,366,571.32` (`142.8 MWh`) vs AEMO Baseline `A$1,129,787.13` (`375.2 MWh`) (**+236,784.19**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.79 | 10.55 | -28.7% |
| QLD1 | 12.69 | 9.44 | -25.6% |
| SA1 | 34.76 | 29.23 | -15.9% |
| TAS1 | 14.90 | 11.62 | -22.0% |
| VIC1 | 15.89 | 12.23 | -23.0% |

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
