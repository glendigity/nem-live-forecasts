# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T14:05:00+11:00`
- **Published (Sydney):** `2026-12-29T13:57:46.701738+11:00` (**`+134s`** before interval start)
- **SHA-256 Digest:** `dde87b7031ec2a1b688566aec72bbce58f61a7d46a0e320b80bd8f77217a42e1`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1405.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.02 | **85.16** | 74.8 / 84.6 / 97.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 75.94 | **80.75** | 71.7 / 79.9 / 92.9 | -100.0 MW | +0.0 MW |
| **SA1** | -50.52 | **-44.55** | -68.2 / -44.4 / -21.0 | +0.0 MW | -100.0 MW |
| **TAS1** | 39.87 | **44.74** | 29.3 / 43.1 / 66.1 | -100.0 MW | -100.0 MW |
| **VIC1** | 39.35 | **18.48** | -40.6 / 20.9 / 74.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5549` (`v3`: 825 · `v4`: 1516 · `v5`: 3208)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,216,154.67` vs AEMO Baseline `A$1,843,346.97` (**+372,807.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,175,414.70` vs AEMO Baseline `A$1,805,128.40` (**+370,286.30**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$53,571.82` vs AEMO Baseline `A$61,111.91` (**-7,540.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,225,398.95` (`381.2 MWh`) vs AEMO Baseline `A$1,855,725.39` (`284.8 MWh`) (**+369,673.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.18 | 9.27 | -23.9% |
| QLD1 | 10.41 | 7.87 | -24.4% |
| SA1 | 27.84 | 22.50 | -19.2% |
| TAS1 | 19.21 | 13.28 | -30.9% |
| VIC1 | 22.65 | 16.25 | -28.3% |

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
