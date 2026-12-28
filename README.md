# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T06:55:00+11:00`
- **Published (Sydney):** `2026-12-29T06:47:11.827631+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `ac520691083f0b18f5835ad21f1408c0829969caf0e4d5815a9934fe73e769e6`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0655.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.40 | **86.24** | 72.9 / 86.9 / 97.9 | +0.0 MW | +100.0 MW |
| **QLD1** | 101.86 | **92.12** | 76.9 / 92.3 / 106.7 | +0.0 MW | +0.0 MW |
| **SA1** | 36.34 | **23.43** | 3.0 / 24.3 / 41.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.11 | **38.22** | 12.1 / 37.8 / 66.8 | +0.0 MW | +100.0 MW |
| **VIC1** | 0.01 | **0.10** | -3.8 / -0.1 / 4.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5463` (`v3`: 825 · `v4`: 1516 · `v5`: 3122)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,189,476.31` vs AEMO Baseline `A$1,814,473.65` (**+375,002.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,149,400.81` vs AEMO Baseline `A$1,776,866.66` (**+372,534.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,277.44` vs AEMO Baseline `A$59,582.57` (**-7,305.13**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,178,348.73` (`220.1 MWh`) vs AEMO Baseline `A$1,816,198.84` (`244.3 MWh`) (**+362,149.88**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.26 | 9.31 | -24.1% |
| QLD1 | 10.47 | 7.91 | -24.4% |
| SA1 | 27.79 | 22.43 | -19.3% |
| TAS1 | 18.67 | 12.99 | -30.4% |
| VIC1 | 22.04 | 15.89 | -27.9% |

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
